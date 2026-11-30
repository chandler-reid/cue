# Priority 4.4: Downloader Component Design

**Date:** October 6, 2025
**Status:** Design Complete
**Component:** Package downloader with resumable downloads and verification

---

## Overview

The Downloader handles downloading update packages with resumable downloads, progress tracking, and verification. It's designed for large files (10MB-500MB) that can't be loaded entirely into memory.

### Core Responsibilities

1. **Download packages** - Fetch update packages from CDN/server
2. **Resume interrupted downloads** - Use HTTP range requests to continue partial downloads
3. **Track progress** - Real-time progress updates (bytes, percentage, speed)
4. **Verify integrity** - SHA-256 checksum verification
5. **Verify authenticity** - Ed25519 signature verification (via SignatureVerifier)
6. **Handle failures** - Retry with exponential backoff, graceful cancellation
7. **Manage disk space** - Check available space before downloading

---

## Design Decisions

### Why Streaming Downloads?

Plugin packages can be large:

- **VST3:** 50-200MB
- **AU:** 30-150MB
- **AAX:** 40-180MB

**Loading entire package into memory would:**

- Consume excessive RAM in DAW (bad for audio processing)
- Cause crashes on memory-constrained systems
- Be slow for large files

**Streaming approach:**

- Write directly to disk in chunks (64KB at a time)
- Minimal memory footprint (~1MB buffer)
- Concurrent SHA-256 hashing while downloading

### Resumable Downloads (HTTP Range Requests)

```http
# If download interrupted at 50MB of 100MB file:
# Resume from byte 52,428,800 instead of starting over

GET /plugin-1.2.3-macos.zip HTTP/1.1
Range: bytes=52428800-
```

**Benefits:**

- Saves bandwidth
- Faster for large files on slow connections
- Better user experience (don't lose progress)

**Server Requirements:**

- Must support HTTP `Range` requests
- Returns `206 Partial Content` instead of `200 OK`
- Should return `Accept-Ranges: bytes` header

**Implementation Note:**
When resuming, we must re-hash the existing partial file to continue SHA-256 verification correctly.

### Progress Tracking

```cpp
struct DownloadProgress {
    uint64_t bytes_downloaded;
    uint64_t total_bytes;
    double percentage;              // 0.0 to 100.0
    uint64_t bytes_per_second;      // Download speed
    std::chrono::seconds eta;       // Estimated time remaining
};
```

**Progress Callback:**

```cpp
using ProgressCallback = std::function<void(const DownloadProgress&)>;

// Called every 250ms or when progress changes significantly
// Used by UI to update progress bars
```

---

## Data Structures

### Download Request

```cpp
struct DownloadRequest {
    std::string url;                    // Package URL
    std::filesystem::path destination;  // Where to save file
    std::string expected_checksum;      // SHA-256 hash (hex string)
    uint64_t expected_size;             // File size in bytes
    bool resume_if_possible;            // Try to resume partial downloads
    std::chrono::milliseconds timeout{300000};  // 5 minutes
    ProgressCallback progress_callback; // Optional progress updates
};

struct DownloadResult {
    std::filesystem::path file_path;
    uint64_t bytes_downloaded;
    std::chrono::milliseconds duration;
    bool resumed;                       // Was resumed from partial download?
};
```

### Download State

```cpp
enum class DownloadState {
    IDLE,
    DOWNLOADING,
    PAUSED,
    VERIFYING,
    COMPLETED,
    FAILED,
    CANCELLED
};

struct DownloadInfo {
    DownloadState state;
    DownloadProgress progress;
    std::optional<Error> error;
};
```

---

## Implementation

### Class Interface

```cpp
class Downloader {
public:
    Downloader(
        std::unique_ptr<IHttpClient> http_client,
        SignatureVerifier& signature_verifier,
        const std::filesystem::path& download_dir
    );

    // Main entry point - download and verify package
    Result<DownloadResult> download(const DownloadRequest& request);

    // Async version (returns immediately, calls callback on completion)
    void downloadAsync(
        const DownloadRequest& request,
        std::function<void(Result<DownloadResult>)> callback
    );

    // Control operations
    void pause();
    void resume();
    void cancel();

    // State queries
    DownloadState getState() const;
    DownloadProgress getProgress() const;

private:
    std::unique_ptr<IHttpClient> http_client_;
    SignatureVerifier& signature_verifier_;
    std::filesystem::path download_dir_;
    TelemetryClient telemetry_;

    std::atomic<DownloadState> state_{DownloadState::IDLE};
    std::atomic<bool> cancel_requested_{false};
    DownloadProgress current_progress_;
    std::mutex progress_mutex_;

    // Internal methods
    Result<DownloadResult> downloadWithResume(const DownloadRequest& request);
    Result<uint64_t> getExistingFileSize(const std::filesystem::path& path);
    Result<void> verifyChecksum(
        const std::filesystem::path& path,
        const std::string& expected_checksum
    );
    Result<void> verifySignature(
        const std::filesystem::path& package_path,
        const std::filesystem::path& signature_path
    );
    bool hasEnoughDiskSpace(uint64_t required_bytes);
    void updateProgress(const DownloadProgress& progress);
};
```

### Download Implementation

```cpp
Result<DownloadResult> Downloader::download(const DownloadRequest& request) {
    telemetry_.logEvent("download_started", {
        {"url", request.url},
        {"size_bytes", std::to_string(request.expected_size)}
    });

    auto start_time = std::chrono::high_resolution_clock::now();

    // Step 1: Check disk space
    if (!hasEnoughDiskSpace(request.expected_size)) {
        return std::unexpected(
            Error(ErrorCode::INSUFFICIENT_DISK_SPACE)
                .with_context("required_bytes", std::to_string(request.expected_size))
        );
    }

    // Step 2: Prepare download directory
    std::filesystem::create_directories(request.destination.parent_path());

    // Step 3: Check for partial download
    uint64_t resume_from = 0;
    bool resuming = false;

    if (request.resume_if_possible) {
        auto existing_size = getExistingFileSize(request.destination);
        if (existing_size.has_value() && *existing_size > 0) {
            resume_from = *existing_size;
            resuming = true;

            telemetry_.logEvent("download_resuming", {
                {"resume_from_bytes", std::to_string(resume_from)}
            });
        }
    }

    // Step 4: Download file (with resume support)
    state_ = DownloadState::DOWNLOADING;

    auto download_result = downloadWithResume(request);
    if (!download_result) {
        state_ = DownloadState::FAILED;
        return std::unexpected(download_result.error());
    }

    // Step 5: Verify checksum
    state_ = DownloadState::VERIFYING;

    auto checksum_result = verifyChecksum(request.destination, request.expected_checksum);
    if (!checksum_result) {
        telemetry_.logEvent("download_checksum_failed", {
            {"expected", request.expected_checksum}
        });

        // Delete corrupted file
        std::filesystem::remove(request.destination);

        state_ = DownloadState::FAILED;
        return std::unexpected(checksum_result.error());
    }

    // Step 6: Verify signature (if .sig file exists)
    auto sig_path = std::filesystem::path(request.destination.string() + ".sig");
    if (std::filesystem::exists(sig_path)) {
        auto sig_result = verifySignature(request.destination, sig_path);
        if (!sig_result) {
            telemetry_.logEvent("download_signature_failed");

            // Delete corrupted file and signature
            std::filesystem::remove(request.destination);
            std::filesystem::remove(sig_path);

            state_ = DownloadState::FAILED;
            return std::unexpected(sig_result.error());
        }
    }

    auto end_time = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
        end_time - start_time
    );

    state_ = DownloadState::COMPLETED;

    telemetry_.logEvent("download_completed", {
        {"duration_ms", std::to_string(duration.count())},
        {"bytes", std::to_string(download_result->bytes_downloaded)},
        {"resumed", resuming ? "true" : "false"}
    });

    return DownloadResult{
        .file_path = request.destination,
        .bytes_downloaded = download_result->bytes_downloaded,
        .duration = duration,
        .resumed = resuming
    };
}
```

### Streaming Download with Resume Support

```cpp
Result<DownloadResult> Downloader::downloadWithResume(const DownloadRequest& request) {
    // Check if we can resume
    uint64_t resume_from = 0;
    std::ios::openmode open_mode = std::ios::binary | std::ios::out;

    if (request.resume_if_possible) {
        auto existing_size = getExistingFileSize(request.destination);
        if (existing_size.has_value() && *existing_size > 0) {
            resume_from = *existing_size;
            open_mode |= std::ios::app;  // Append mode
        }
    }

    // Open file for writing
    std::ofstream output_file(request.destination, open_mode);
    if (!output_file) {
        return std::unexpected(
            Error(ErrorCode::FILE_WRITE_ERROR)
                .with_context("path", request.destination.string())
        );
    }

    // Prepare HTTP request
    HttpHeaders headers;
    headers.set("User-Agent", "YourPlugin/1.0.0");

    if (resume_from > 0) {
        // Request range from resume point to end
        headers.set("Range", "bytes=" + std::to_string(resume_from) + "-");
    }

    // Setup progress tracking
    uint64_t bytes_downloaded = resume_from;
    uint64_t total_bytes = request.expected_size;
    auto last_progress_update = std::chrono::steady_clock::now();
    auto download_start = std::chrono::steady_clock::now();

    // SHA-256 streaming hash
    crypto_hash_sha256_state hash_state;
    crypto_hash_sha256_init(&hash_state);

    // If resuming, we need to re-hash the existing data
    if (resume_from > 0) {
        std::ifstream existing_file(request.destination, std::ios::binary);
        std::array<char, 65536> buffer;

        while (existing_file.read(buffer.data(), buffer.size()) || existing_file.gcount() > 0) {
            crypto_hash_sha256_update(
                &hash_state,
                reinterpret_cast<const unsigned char*>(buffer.data()),
                existing_file.gcount()
            );
        }
    }

    // Download callback - called for each chunk received
    auto write_callback = [&](const char* data, size_t size) -> bool {
        // Check for cancellation
        if (cancel_requested_) {
            return false;  // Abort download
        }

        // Write to file
        output_file.write(data, size);
        if (!output_file) {
            return false;  // Write error
        }

        // Update hash
        crypto_hash_sha256_update(
            &hash_state,
            reinterpret_cast<const unsigned char*>(data),
            size
        );

        // Update progress
        bytes_downloaded += size;

        auto now = std::chrono::steady_clock::now();
        auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
            now - download_start
        );

        // Update progress callback every 250ms
        if (now - last_progress_update > std::chrono::milliseconds(250)) {
            double percentage = (bytes_downloaded * 100.0) / total_bytes;
            uint64_t bytes_per_second = 0;

            if (elapsed.count() > 0) {
                bytes_per_second = (bytes_downloaded * 1000) / elapsed.count();
            }

            std::chrono::seconds eta{0};
            if (bytes_per_second > 0) {
                uint64_t bytes_remaining = total_bytes - bytes_downloaded;
                eta = std::chrono::seconds(bytes_remaining / bytes_per_second);
            }

            DownloadProgress progress{
                .bytes_downloaded = bytes_downloaded,
                .total_bytes = total_bytes,
                .percentage = percentage,
                .bytes_per_second = bytes_per_second,
                .eta = eta
            };

            updateProgress(progress);

            if (request.progress_callback) {
                request.progress_callback(progress);
            }

            last_progress_update = now;
        }

        return true;  // Continue download
    };

    // Make HTTP request with streaming callback
    auto response = http_client_->getStreaming(
        request.url,
        headers,
        write_callback
    );

    output_file.close();

    if (!response.has_value()) {
        return std::unexpected(response.error());
    }

    // Check HTTP status
    if (resume_from > 0) {
        // Expect 206 Partial Content
        if (response->status_code != 206) {
            return std::unexpected(
                Error(ErrorCode::RESUME_NOT_SUPPORTED)
                    .with_context("status_code", std::to_string(response->status_code))
            );
        }
    } else {
        // Expect 200 OK
        if (response->status_code != 200) {
            return std::unexpected(
                Error(ErrorCode::HTTP_ERROR)
                    .with_context("status_code", std::to_string(response->status_code))
            );
        }
    }

    // Verify size matches
    if (bytes_downloaded != total_bytes) {
        return std::unexpected(
            Error(ErrorCode::INCOMPLETE_DOWNLOAD)
                .with_context("expected_bytes", std::to_string(total_bytes))
                .with_context("downloaded_bytes", std::to_string(bytes_downloaded))
        );
    }

    return DownloadResult{
        .file_path = request.destination,
        .bytes_downloaded = bytes_downloaded,
        .duration = response->latency,
        .resumed = resume_from > 0
    };
}
```

**Key Implementation Details:**

1. **Resume Logic:**
   - Check existing file size
   - Add `Range: bytes=X-` header
   - Open file in append mode
   - Re-hash existing data before continuing

2. **Streaming:**
   - Write callback receives chunks (64KB typical)
   - Write directly to disk
   - Update SHA-256 hash incrementally
   - Track progress

3. **Cancellation:**
   - Write callback returns `false` to abort
   - Atomic flag checked on each chunk

### Verification Methods

```cpp
Result<void> Downloader::verifyChecksum(
    const std::filesystem::path& path,
    const std::string& expected_checksum) {

    telemetry_.logEvent("checksum_verification_started");

    // Read file and compute SHA-256
    std::ifstream file(path, std::ios::binary);
    if (!file) {
        return std::unexpected(
            Error(ErrorCode::FILE_READ_ERROR)
                .with_context("path", path.string())
        );
    }

    crypto_hash_sha256_state state;
    crypto_hash_sha256_init(&state);

    std::array<char, 65536> buffer;
    while (file.read(buffer.data(), buffer.size()) || file.gcount() > 0) {
        crypto_hash_sha256_update(
            &state,
            reinterpret_cast<const unsigned char*>(buffer.data()),
            file.gcount()
        );
    }

    std::array<unsigned char, 32> hash;
    crypto_hash_sha256_final(&state, hash.data());

    // Convert to hex string
    std::stringstream ss;
    for (auto byte : hash) {
        ss << std::hex << std::setw(2) << std::setfill('0') << (int)byte;
    }
    std::string computed_checksum = ss.str();

    if (computed_checksum != expected_checksum) {
        telemetry_.logEvent("checksum_verification_failed", {
            {"expected", expected_checksum},
            {"computed", computed_checksum}
        });

        return std::unexpected(
            Error(ErrorCode::CHECKSUM_MISMATCH)
                .with_context("expected", expected_checksum)
                .with_context("computed", computed_checksum)
        );
    }

    telemetry_.logEvent("checksum_verification_succeeded");
    return {};
}

Result<void> Downloader::verifySignature(
    const std::filesystem::path& package_path,
    const std::filesystem::path& signature_path) {

    // Delegate to SignatureVerifier (from Priority 4.2)
    return signature_verifier_.verifyPackage(package_path, signature_path);
}
```

### Helper Methods

```cpp
Result<uint64_t> Downloader::getExistingFileSize(const std::filesystem::path& path) {
    if (!std::filesystem::exists(path)) {
        return 0;
    }

    try {
        return std::filesystem::file_size(path);
    } catch (const std::exception& e) {
        return std::unexpected(
            Error(ErrorCode::FILE_ACCESS_ERROR)
                .with_context("path", path.string())
                .with_context("error", e.what())
        );
    }
}

bool Downloader::hasEnoughDiskSpace(uint64_t required_bytes) {
    try {
        auto space_info = std::filesystem::space(download_dir_);

        // Add 10% buffer for safety
        uint64_t required_with_buffer = required_bytes * 1.1;

        if (space_info.available < required_with_buffer) {
            telemetry_.logEvent("insufficient_disk_space", {
                {"required_bytes", std::to_string(required_bytes)},
                {"available_bytes", std::to_string(space_info.available)}
            });
            return false;
        }

        return true;

    } catch (const std::exception& e) {
        // If we can't determine disk space, assume we have enough
        telemetry_.logEvent("disk_space_check_failed", {
            {"error", e.what()}
        });
        return true;
    }
}

void Downloader::updateProgress(const DownloadProgress& progress) {
    std::lock_guard<std::mutex> lock(progress_mutex_);
    current_progress_ = progress;
}

DownloadProgress Downloader::getProgress() const {
    std::lock_guard<std::mutex> lock(progress_mutex_);
    return current_progress_;
}
```

### Async Download Support

```cpp
void Downloader::downloadAsync(
    const DownloadRequest& request,
    std::function<void(Result<DownloadResult>)> callback) {

    // Launch download on background thread
    std::thread download_thread([this, request, callback]() {
        auto result = download(request);
        callback(result);
    });

    download_thread.detach();
}
```

### Control Operations

```cpp
void Downloader::pause() {
    if (state_ == DownloadState::DOWNLOADING) {
        state_ = DownloadState::PAUSED;
        telemetry_.logEvent("download_paused");
    }
}

void Downloader::resume() {
    if (state_ == DownloadState::PAUSED) {
        state_ = DownloadState::DOWNLOADING;
        telemetry_.logEvent("download_resumed");
    }
}

void Downloader::cancel() {
    cancel_requested_ = true;
    state_ = DownloadState::CANCELLED;
    telemetry_.logEvent("download_cancelled");
}

DownloadState Downloader::getState() const {
    return state_.load();
}
```

---

## HTTP Client Streaming Support

The existing `IHttpClient` interface needs a streaming method:

```cpp
class IHttpClient {
public:
    virtual ~IHttpClient() = default;

    // Existing method
    virtual Result<HttpResponse> get(
        const std::string& url,
        const HttpHeaders& headers = {}
    ) = 0;

    // New streaming method
    virtual Result<HttpResponse> getStreaming(
        const std::string& url,
        const HttpHeaders& headers,
        std::function<bool(const char* data, size_t size)> write_callback
    ) = 0;
};
```

### libcurl Streaming Implementation

```cpp
Result<HttpResponse> CurlHttpClient::getStreaming(
    const std::string& url,
    const HttpHeaders& headers,
    std::function<bool(const char* data, size_t size)> write_callback) {

    CURL* curl = curl_easy_init();
    if (!curl) {
        return std::unexpected(Error(ErrorCode::HTTP_CLIENT_INIT_FAILED));
    }

    // Response headers
    HttpHeaders response_headers;

    // Set URL
    curl_easy_setopt(curl, CURLOPT_URL, url.c_str());

    // HTTPS settings
    curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 1L);
    curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 2L);
    curl_easy_setopt(curl, CURLOPT_SSLVERSION, CURL_SSLVERSION_TLSv1_2);

    // Timeout (5 minutes for large files)
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 300L);

    // Follow redirects
    curl_easy_setopt(curl, CURLOPT_FOLLOWLOCATION, 1L);
    curl_easy_setopt(curl, CURLOPT_MAXREDIRS, 5L);

    // Request headers
    struct curl_slist* header_list = nullptr;
    for (const auto& [key, value] : headers.headers) {
        std::string header = key + ": " + value;
        header_list = curl_slist_append(header_list, header.c_str());
    }
    if (header_list) {
        curl_easy_setopt(curl, CURLOPT_HTTPHEADER, header_list);
    }

    // Streaming write callback
    auto write_func = [](char* ptr, size_t size, size_t nmemb, void* userdata) -> size_t {
        auto* callback = static_cast<std::function<bool(const char*, size_t)>*>(userdata);
        size_t total_size = size * nmemb;

        // Call user's callback
        bool should_continue = (*callback)(ptr, total_size);

        if (!should_continue) {
            // Return 0 to abort transfer
            return 0;
        }

        return total_size;
    };

    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, write_func);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &write_callback);

    // Header callback
    curl_easy_setopt(curl, CURLOPT_HEADERFUNCTION, HeaderCallback);
    curl_easy_setopt(curl, CURLOPT_HEADERDATA, &response_headers);

    // Perform request
    auto start = std::chrono::high_resolution_clock::now();
    CURLcode res = curl_easy_perform(curl);
    auto end = std::chrono::high_resolution_clock::now();
    auto latency = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

    // Clean up
    if (header_list) {
        curl_slist_free_all(header_list);
    }

    // Check for errors
    if (res == CURLE_WRITE_ERROR) {
        // User cancelled via write callback
        curl_easy_cleanup(curl);
        return std::unexpected(Error(ErrorCode::DOWNLOAD_CANCELLED));
    }

    if (res != CURLE_OK) {
        curl_easy_cleanup(curl);
        return std::unexpected(
            Error(curlErrorToErrorCode(res))
                .with_context("curl_error", curl_easy_strerror(res))
        );
    }

    // Get HTTP status code
    long status_code;
    curl_easy_getinfo(curl, CURLINFO_RESPONSE_CODE, &status_code);

    curl_easy_cleanup(curl);

    return HttpResponse{
        .status_code = static_cast<int>(status_code),
        .headers = response_headers,
        .body = "",  // Body was streamed via callback
        .latency = latency
    };
}
```

**Key Configuration:**

- `CURLOPT_TIMEOUT: 300L` - 5 minute timeout for large downloads
- `CURLOPT_WRITEFUNCTION` - Custom callback for streaming
- Write callback returns `0` to abort (for cancellation)

---

## Testing Strategy

### Unit Tests

```cpp
class DownloaderTest : public ::testing::Test {
protected:
    void SetUp() override {
        mock_http_client_ = std::make_unique<MockHttpClient>();
        signature_verifier_ = std::make_unique<SignatureVerifier>(
            PublicKeyStore::createDefault()
        );

        temp_dir_ = createTempDirectory();

        downloader_ = std::make_unique<Downloader>(
            std::move(mock_http_client_),
            *signature_verifier_,
            temp_dir_
        );
    }

    std::unique_ptr<MockHttpClient> mock_http_client_;
    std::unique_ptr<SignatureVerifier> signature_verifier_;
    std::unique_ptr<Downloader> downloader_;
    std::filesystem::path temp_dir_;

    std::string computeSHA256(const std::string& data) {
        std::array<unsigned char, 32> hash;
        crypto_hash_sha256(
            hash.data(),
            reinterpret_cast<const unsigned char*>(data.data()),
            data.size()
        );

        std::stringstream ss;
        for (auto byte : hash) {
            ss << std::hex << std::setw(2) << std::setfill('0') << (int)byte;
        }
        return ss.str();
    }
};

// Test: Successful download
TEST_F(DownloaderTest, SuccessfulDownload) {
    std::string test_data = "test package data";
    std::string checksum = computeSHA256(test_data);

    EXPECT_CALL(*mock_http_client_, getStreaming(_, _, _))
        .WillOnce([&](const std::string& url, const HttpHeaders& headers,
                      auto write_callback) {
            // Simulate download
            write_callback(test_data.data(), test_data.size());

            return HttpResponse{
                .status_code = 200,
                .headers = HttpHeaders(),
                .body = "",
                .latency = std::chrono::milliseconds(100)
            };
        });

    DownloadRequest request{
        .url = "https://cdn.example.com/package.zip",
        .destination = temp_dir_ / "package.zip",
        .expected_checksum = checksum,
        .expected_size = test_data.size(),
        .resume_if_possible = false
    };

    auto result = downloader_->download(request);

    ASSERT_TRUE(result.has_value());
    EXPECT_EQ(result->bytes_downloaded, test_data.size());
    EXPECT_TRUE(std::filesystem::exists(request.destination));
}

// Test: Resume partial download
TEST_F(DownloaderTest, ResumePartialDownload) {
    std::string part1 = "first half";
    std::string part2 = "second half";
    std::string full_data = part1 + part2;
    std::string checksum = computeSHA256(full_data);

    auto package_path = temp_dir_ / "package.zip";

    // Write partial file
    std::ofstream partial_file(package_path, std::ios::binary);
    partial_file.write(part1.data(), part1.size());
    partial_file.close();

    EXPECT_CALL(*mock_http_client_, getStreaming(_, _, _))
        .WillOnce([&](const std::string& url, const HttpHeaders& headers,
                      auto write_callback) {
            // Verify Range header
            auto range = headers.get("Range");
            EXPECT_TRUE(range.has_value());
            EXPECT_EQ(*range, "bytes=" + std::to_string(part1.size()) + "-");

            // Send remaining data
            write_callback(part2.data(), part2.size());

            return HttpResponse{
                .status_code = 206,  // Partial Content
                .headers = HttpHeaders(),
                .body = "",
                .latency = std::chrono::milliseconds(50)
            };
        });

    DownloadRequest request{
        .url = "https://cdn.example.com/package.zip",
        .destination = package_path,
        .expected_checksum = checksum,
        .expected_size = full_data.size(),
        .resume_if_possible = true
    };

    auto result = downloader_->download(request);

    ASSERT_TRUE(result.has_value());
    EXPECT_TRUE(result->resumed);
    EXPECT_EQ(result->bytes_downloaded, full_data.size());
}

// Test: Progress callback
TEST_F(DownloaderTest, ProgressCallback) {
    std::string test_data(10000, 'x');  // 10KB
    std::string checksum = computeSHA256(test_data);

    std::vector<DownloadProgress> progress_updates;

    EXPECT_CALL(*mock_http_client_, getStreaming(_, _, _))
        .WillOnce([&](const std::string& url, const HttpHeaders& headers,
                      auto write_callback) {
            // Send data in chunks
            size_t chunk_size = 1000;
            for (size_t i = 0; i < test_data.size(); i += chunk_size) {
                size_t size = std::min(chunk_size, test_data.size() - i);
                write_callback(test_data.data() + i, size);

                // Small delay to trigger progress updates
                std::this_thread::sleep_for(std::chrono::milliseconds(100));
            }

            return HttpResponse{.status_code = 200};
        });

    DownloadRequest request{
        .url = "https://cdn.example.com/package.zip",
        .destination = temp_dir_ / "package.zip",
        .expected_checksum = checksum,
        .expected_size = test_data.size(),
        .progress_callback = [&](const DownloadProgress& progress) {
            progress_updates.push_back(progress);
        }
    };

    auto result = downloader_->download(request);

    ASSERT_TRUE(result.has_value());
    EXPECT_GT(progress_updates.size(), 0);

    // Verify progress increases
    for (size_t i = 1; i < progress_updates.size(); i++) {
        EXPECT_GE(progress_updates[i].percentage,
                  progress_updates[i-1].percentage);
    }
}

// Test: Checksum mismatch
TEST_F(DownloaderTest, ChecksumMismatch) {
    std::string test_data = "test data";
    std::string wrong_checksum = "0000000000000000000000000000000000000000000000000000000000000000";

    EXPECT_CALL(*mock_http_client_, getStreaming(_, _, _))
        .WillOnce([&](const std::string& url, const HttpHeaders& headers,
                      auto write_callback) {
            write_callback(test_data.data(), test_data.size());
            return HttpResponse{.status_code = 200};
        });

    DownloadRequest request{
        .url = "https://cdn.example.com/package.zip",
        .destination = temp_dir_ / "package.zip",
        .expected_checksum = wrong_checksum,
        .expected_size = test_data.size()
    };

    auto result = downloader_->download(request);

    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::CHECKSUM_MISMATCH);

    // File should be deleted
    EXPECT_FALSE(std::filesystem::exists(request.destination));
}

// Test: Insufficient disk space
TEST_F(DownloaderTest, InsufficientDiskSpace) {
    DownloadRequest request{
        .url = "https://cdn.example.com/package.zip",
        .destination = temp_dir_ / "package.zip",
        .expected_checksum = "abc123",
        .expected_size = std::numeric_limits<uint64_t>::max()  // Impossibly large
    };

    auto result = downloader_->download(request);

    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::INSUFFICIENT_DISK_SPACE);
}

// Test: Download cancellation
TEST_F(DownloaderTest, DownloadCancellation) {
    std::string large_data(1000000, 'x');  // 1MB

    EXPECT_CALL(*mock_http_client_, getStreaming(_, _, _))
        .WillOnce([&](const std::string& url, const HttpHeaders& headers,
                      auto write_callback) {
            // Send data in chunks
            size_t chunk_size = 10000;
            for (size_t i = 0; i < large_data.size(); i += chunk_size) {
                size_t size = std::min(chunk_size, large_data.size() - i);
                bool should_continue = write_callback(large_data.data() + i, size);

                if (!should_continue) {
                    return std::unexpected(Error(ErrorCode::DOWNLOAD_CANCELLED));
                }
            }

            return HttpResponse{.status_code = 200};
        });

    DownloadRequest request{
        .url = "https://cdn.example.com/package.zip",
        .destination = temp_dir_ / "package.zip",
        .expected_checksum = "abc123",
        .expected_size = large_data.size(),
        .progress_callback = [&](const DownloadProgress& progress) {
            // Cancel after 20% downloaded
            if (progress.percentage > 20.0) {
                downloader_->cancel();
            }
        }
    };

    auto result = downloader_->download(request);

    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(downloader_->getState(), DownloadState::CANCELLED);
}
```

### Integration Tests

```cpp
// Test with real HTTP client and test server
TEST(DownloaderIntegration, RealDownload) {
    // Start test HTTP server
    TestServer server(8080);
    std::string test_data(1024 * 1024, 'x');  // 1MB
    server.serveFile("/package.zip", test_data);

    auto http_client = std::make_unique<CurlHttpClient>();
    auto signature_verifier = SignatureVerifier(PublicKeyStore::createDefault());
    auto temp_dir = createTempDirectory();

    Downloader downloader(
        std::move(http_client),
        signature_verifier,
        temp_dir
    );

    std::string checksum = computeSHA256(test_data);

    DownloadRequest request{
        .url = "http://localhost:8080/package.zip",
        .destination = temp_dir / "package.zip",
        .expected_checksum = checksum,
        .expected_size = test_data.size()
    };

    auto result = downloader.download(request);

    ASSERT_TRUE(result.has_value());
    EXPECT_EQ(result->bytes_downloaded, test_data.size());
}

// Test resume with interrupted download
TEST(DownloaderIntegration, ResumeInterruptedDownload) {
    TestServer server(8080);
    std::string full_data(2 * 1024 * 1024, 'y');  // 2MB
    server.serveFile("/package.zip", full_data);
    server.setSupportRangeRequests(true);

    auto http_client = std::make_unique<CurlHttpClient>();
    auto signature_verifier = SignatureVerifier(PublicKeyStore::createDefault());
    auto temp_dir = createTempDirectory();

    Downloader downloader(
        std::move(http_client),
        signature_verifier,
        temp_dir
    );

    std::string checksum = computeSHA256(full_data);
    auto destination = temp_dir / "package.zip";

    // First attempt - download half then "crash"
    {
        DownloadRequest request{
            .url = "http://localhost:8080/package.zip",
            .destination = destination,
            .expected_checksum = checksum,
            .expected_size = full_data.size(),
            .progress_callback = [&](const DownloadProgress& progress) {
                // Simulate crash at 50%
                if (progress.percentage > 50.0) {
                    downloader.cancel();
                }
            }
        };

        auto result = downloader.download(request);
        EXPECT_FALSE(result.has_value());
    }

    // Second attempt - resume from 50%
    {
        DownloadRequest request{
            .url = "http://localhost:8080/package.zip",
            .destination = destination,
            .expected_checksum = checksum,
            .expected_size = full_data.size(),
            .resume_if_possible = true
        };

        auto result = downloader.download(request);

        ASSERT_TRUE(result.has_value());
        EXPECT_TRUE(result->resumed);
        EXPECT_EQ(result->bytes_downloaded, full_data.size());
    }
}
```

---

## Usage Examples

### In UpdateClient

```cpp
class UpdateClient {
private:
    Downloader downloader_;

public:
    Result<void> downloadUpdate(const UpdateInfo& info) {
        // Build download request
        DownloadRequest request{
            .url = info.build.download_url,
            .destination = getDownloadPath(info.version),
            .expected_checksum = info.build.checksum_sha256,
            .expected_size = info.build.size_bytes,
            .resume_if_possible = true,
            .progress_callback = [this](const DownloadProgress& progress) {
                // Update UI
                ui_controller_.updateDownloadProgress(progress);

                // Log milestones
                if (progress.percentage >= 25.0 && progress.percentage < 26.0) {
                    telemetry_.logEvent("download_progress_25");
                }
            }
        };

        // Show download UI
        ui_controller_.showDownloadDialog(info.version);

        // Download package
        auto result = downloader_.download(request);

        if (!result) {
            ui_controller_.hideDownloadDialog();
            ui_controller_.showError(
                getUserFriendlyError(result.error())
            );
            return std::unexpected(result.error());
        }

        // Also download signature file
        auto sig_url = info.build.download_url + ".sig";
        auto sig_path = result->file_path.string() + ".sig";

        auto sig_response = http_client_.get(sig_url);
        if (sig_response) {
            std::ofstream sig_file(sig_path);
            sig_file << sig_response->body;
        }

        ui_controller_.hideDownloadDialog();

        telemetry_.logEvent("update_downloaded", {
            {"version", info.version},
            {"bytes", std::to_string(result->bytes_downloaded)},
            {"duration_ms", std::to_string(result->duration.count())},
            {"resumed", result->resumed ? "true" : "false"}
        });

        return {};
    }
};
```

### UI Integration Example

```cpp
// In your web view UI
void UIController::updateDownloadProgress(const DownloadProgress& progress) {
    // Send progress to web view
    nlohmann::json progress_json;
    progress_json["bytesDownloaded"] = progress.bytes_downloaded;
    progress_json["totalBytes"] = progress.total_bytes;
    progress_json["percentage"] = progress.percentage;
    progress_json["speedMBps"] = progress.bytes_per_second / (1024.0 * 1024.0);
    progress_json["etaSeconds"] = progress.eta.count();

    webView->evaluateJavaScript(
        "updateDownloadProgress(" + progress_json.dump() + ")"
    );
}

// JavaScript in web view
function updateDownloadProgress(progress) {
    document.getElementById('progress-bar').style.width = progress.percentage + '%';
    document.getElementById('progress-text').textContent =
        `${progress.percentage.toFixed(1)}% (${formatBytes(progress.bytesDownloaded)} / ${formatBytes(progress.totalBytes)})`;
    document.getElementById('speed').textContent =
        `${progress.speedMBps.toFixed(2)} MB/s`;
    document.getElementById('eta').textContent =
        `${formatTime(progress.etaSeconds)} remaining`;
}

function formatBytes(bytes) {
    if (bytes < 1024) return bytes + ' B';
    if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + ' KB';
    return (bytes / (1024 * 1024)).toFixed(1) + ' MB';
}

function formatTime(seconds) {
    if (seconds < 60) return seconds + ' seconds';
    const minutes = Math.floor(seconds / 60);
    return minutes + ' minute' + (minutes !== 1 ? 's' : '');
}
```

---

## Error Handling

### Error Codes

```cpp
enum class ErrorCode {
    // Download errors
    DOWNLOAD_FAILED,
    DOWNLOAD_CANCELLED,
    RESUME_NOT_SUPPORTED,
    INCOMPLETE_DOWNLOAD,

    // Verification errors
    CHECKSUM_MISMATCH,
    SIGNATURE_INVALID,

    // File errors
    FILE_WRITE_ERROR,
    FILE_READ_ERROR,
    FILE_ACCESS_ERROR,
    INSUFFICIENT_DISK_SPACE,

    // Network errors (inherited from ManifestFetcher)
    NETWORK_UNREACHABLE,
    CONNECTION_TIMEOUT,
    HTTP_ERROR,

    // Other
    UNKNOWN_ERROR
};
```

### User-Friendly Messages

```cpp
std::string getUserFriendlyError(const Error& error) {
    switch (error.code) {
        case ErrorCode::CHECKSUM_MISMATCH:
            return "Downloaded file is corrupted. Please try downloading again.";

        case ErrorCode::INSUFFICIENT_DISK_SPACE:
            return "Not enough disk space to download update. "
                   "Please free up some space and try again.";

        case ErrorCode::DOWNLOAD_CANCELLED:
            return "Download was cancelled.";

        case ErrorCode::RESUME_NOT_SUPPORTED:
            return "Unable to resume download. Starting from beginning...";

        case ErrorCode::INCOMPLETE_DOWNLOAD:
            return "Download incomplete. Please try again.";

        case ErrorCode::FILE_WRITE_ERROR:
            return "Unable to save downloaded file. Check folder permissions.";

        case ErrorCode::NETWORK_UNREACHABLE:
            return "Unable to connect to download server. Check your internet connection.";

        case ErrorCode::CONNECTION_TIMEOUT:
            return "Download timed out. Please try again.";

        default:
            return "Download failed. Please try again.";
    }
}
```

---

## Key Features Summary

✅ **Streaming downloads** - Minimal memory footprint, handles large files
✅ **Resumable** - HTTP range requests for interrupted downloads
✅ **Progress tracking** - Real-time updates (bytes, percentage, speed, ETA)
✅ **Dual verification** - SHA-256 checksum + Ed25519 signature
✅ **Disk space check** - Prevents download if insufficient space
✅ **Cancellable** - User can cancel mid-download
✅ **Async support** - Non-blocking downloads with callbacks
✅ **Cross-platform** - Works on macOS, Windows, Linux via libcurl
✅ **Testable** - Mock HTTP client for unit tests
✅ **Observable** - Telemetry for download metrics

---

## Implementation Checklist

- [ ] Extend `IHttpClient` with `getStreaming()` method
- [ ] Implement streaming download in `CurlHttpClient`
- [ ] Implement `DownloadRequest` and `DownloadResult` structures
- [ ] Implement `DownloadProgress` tracking
- [ ] Implement `Downloader` class
- [ ] Implement `download()` method
- [ ] Implement `downloadWithResume()` with HTTP range requests
- [ ] Implement streaming SHA-256 hashing
- [ ] Implement `verifyChecksum()` method
- [ ] Implement `verifySignature()` integration
- [ ] Implement disk space checking
- [ ] Implement progress callback system
- [ ] Implement `downloadAsync()` for non-blocking downloads
- [ ] Implement cancellation support
- [ ] Write unit tests with MockHttpClient
- [ ] Write integration tests with test server
- [ ] Test resume functionality
- [ ] Test progress tracking accuracy
- [ ] Test checksum verification
- [ ] Add telemetry events
- [ ] Document download flow

---

## Dependencies

- **libcurl** ≥ 7.70.0 - HTTP client with range request support
- **libsodium** - SHA-256 hashing (crypto_hash_sha256)
- **SignatureVerifier** (from Priority 4.2) - Package signature verification

---

## Performance Characteristics

### Memory Usage

- **Buffer size:** 64KB (configurable)
- **Peak memory:** ~1-2MB regardless of file size
- **SHA-256 state:** ~200 bytes

### Network Efficiency

- **Chunk size:** 64KB (optimal for most networks)
- **Resume granularity:** Byte-level (can resume from any point)
- **Progress updates:** Every 250ms (adjustable)

### Typical Download Times (100 Mbps connection)

- 50MB package: ~4-5 seconds
- 200MB package: ~16-20 seconds
- Resume from 50%: ~Half the original time

---

## Next Component

**Installer** - Platform-specific installation logic:

- Extract .zip archives
- Replace plugin files atomically
- Handle file permissions
- Manage backup/rollback
- Handle locked files (especially on Windows)
- Verify installation success

Ready to continue?
