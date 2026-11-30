# Priority 4.3: ManifestFetcher Component Design

**Date:** October 6, 2025
**Status:** Design Complete
**Component:** HTTP manifest fetcher with caching and retry logic

---

## Overview

The ManifestFetcher downloads update manifests from your server, handles caching, retries, and network failures. It integrates with the SignatureVerifier to ensure downloaded manifests are authentic before returning them to the caller.

### Core Responsibilities

1. **Download manifests** - Fetch from server via HTTPS
2. **Cache manifests** - Avoid redundant downloads, reduce bandwidth
3. **Handle network failures** - Retry with exponential backoff, graceful degradation
4. **Validate freshness** - Use HTTP caching headers (ETag, Last-Modified)
5. **Verify signatures** - Integrate with SignatureVerifier before returning manifest
6. **Support offline mode** - Return cached manifest when network unavailable

---

## Design Decisions

### Why HTTPS Only?

From Priority 1 security decisions:

- **No plain HTTP** - Prevents man-in-the-middle attacks
- **Certificate validation** - Verify server identity
- **Modern TLS** - Require TLS 1.2+

Even with Ed25519 signatures, HTTPS is essential because:

- Prevents attackers from blocking update checks entirely
- Protects metadata (what version you're checking for)
- Defense in depth

### Caching Strategy

```cpp
enum class CachePolicy {
    NO_CACHE,          // Always fetch fresh (for forced checks)
    NORMAL,            // Use cache if valid (default)
    CACHE_ONLY,        // Never hit network (offline mode)
    CACHE_OR_NETWORK   // Try cache first, fallback to network
};
```

**Cache Invalidation:**

- **Time-based:** Cache valid for 1 hour (configurable)
- **ETag-based:** Server returns ETag, client sends `If-None-Match`
- **Manual:** Force refresh on user request

**Cache Location:**

- macOS: `~/Library/Caches/YourPlugin/manifest_cache.json`
- Windows: `%LOCALAPPDATA%\YourPlugin\Cache\manifest_cache.json`
- Linux: `~/.cache/yourplugin/manifest_cache.json`

### Retry Strategy

```cpp
struct RetryConfig {
    int max_retries = 3;
    std::chrono::milliseconds initial_backoff{1000};  // 1 second
    double backoff_multiplier = 2.0;                   // Exponential
    std::chrono::milliseconds max_backoff{30000};     // 30 seconds
    bool retry_on_timeout = true;
    bool retry_on_5xx = true;
    bool retry_on_4xx = false;  // Client errors are permanent
};
```

**Retry Schedule:**

- Attempt 1: Immediate
- Attempt 2: Wait 1s (with ±10% jitter)
- Attempt 3: Wait 2s (with ±10% jitter)
- Attempt 4: Wait 4s (with ±10% jitter)

**Why Jitter?**
Prevents "thundering herd" - if 10,000 clients all fail at the same time, they won't all retry at exactly the same moment.

### HTTP Client Abstraction

Since you're targeting macOS, Windows, and Linux, we need platform-agnostic HTTP:

```cpp
// Abstract interface for HTTP client
class IHttpClient {
public:
    virtual ~IHttpClient() = default;

    virtual Result<HttpResponse> get(
        const std::string& url,
        const HttpHeaders& headers = {}
    ) = 0;
};

// Platform-specific implementations
class CurlHttpClient : public IHttpClient { /* libcurl */ };
class WinHttpClient : public IHttpClient { /* WinHTTP on Windows */ };
class FoundationHttpClient : public IHttpClient { /* NSURLSession on macOS */ };
```

**Recommendation:** Use **libcurl** for all platforms initially (v1), then optimize with native APIs later (v2).

**Why libcurl?**

- Cross-platform (works on macOS, Windows, Linux)
- Battle-tested (used by billions of devices)
- Supports HTTPS, certificate validation, timeouts
- Easy to integrate

---

## Data Structures

### HTTP Structures

```cpp
struct HttpHeaders {
    std::map<std::string, std::string> headers;

    void set(const std::string& key, const std::string& value) {
        headers[key] = value;
    }

    std::optional<std::string> get(const std::string& key) const {
        auto it = headers.find(key);
        return it != headers.end() ? std::optional(it->second) : std::nullopt;
    }
};

struct HttpResponse {
    int status_code;                  // 200, 304, 404, 500, etc.
    HttpHeaders headers;
    std::string body;
    std::chrono::milliseconds latency;
};

enum class HttpError {
    NETWORK_UNREACHABLE,
    DNS_RESOLUTION_FAILED,
    CONNECTION_TIMEOUT,
    SSL_CERTIFICATE_ERROR,
    INVALID_URL,
    HTTP_ERROR,
    UNKNOWN_ERROR
};
```

### Cache Entry

```cpp
struct CachedManifest {
    std::string manifest_json;
    std::string etag;
    int64_t cached_at;                // Unix timestamp
    std::chrono::seconds ttl{3600};   // 1 hour default

    bool isExpired() const {
        auto now = std::chrono::system_clock::now();
        auto cached_time = std::chrono::system_clock::from_time_t(cached_at);
        auto age = std::chrono::duration_cast<std::chrono::seconds>(now - cached_time);
        return age > ttl;
    }
};
```

**Cache File Format (JSON):**

```json
{
  "manifest_json": "{...entire manifest...}",
  "etag": "\"abc123\"",
  "cached_at": 1696118400,
  "ttl": 3600
}
```

### Fetch Request/Result

```cpp
struct FetchRequest {
    std::string url;
    CachePolicy cache_policy;
    std::optional<std::string> etag;           // For conditional requests
    std::optional<int64_t> if_modified_since;  // For conditional requests
    std::chrono::milliseconds timeout{10000};  // 10 seconds
};

struct FetchResult {
    std::string manifest_json;
    bool from_cache;
    std::optional<std::string> etag;
    std::chrono::milliseconds latency;
};
```

---

## Implementation

### Class Interface

```cpp
class ManifestFetcher {
public:
    ManifestFetcher(
        std::unique_ptr<IHttpClient> http_client,
        SignatureVerifier& signature_verifier,
        const std::filesystem::path& cache_dir
    );

    // Main entry point - fetch and verify manifest
    Result<Manifest> fetch(const FetchRequest& request);

    // Cache management
    void clearCache();
    std::optional<CachedManifest> getCached();
    void saveToCache(const std::string& manifest_json, const std::string& etag);

    // Configuration
    void setRetryConfig(const RetryConfig& config);
    void setCacheTTL(std::chrono::seconds ttl);

private:
    std::unique_ptr<IHttpClient> http_client_;
    SignatureVerifier& signature_verifier_;
    std::filesystem::path cache_dir_;
    RetryConfig retry_config_;
    std::chrono::seconds cache_ttl_{3600};
    TelemetryClient telemetry_;

    // Internal methods
    Result<FetchResult> fetchFromNetwork(const FetchRequest& request);
    Result<FetchResult> fetchWithRetry(const FetchRequest& request);
    Result<HttpResponse> makeRequest(const FetchRequest& request, int attempt);
    Result<std::string> loadFromCache();
    bool shouldRetry(const Error& error, int attempt);
    std::chrono::milliseconds calculateBackoff(int attempt);
};
```

### Fetch Implementation (High-Level)

```cpp
Result<Manifest> ManifestFetcher::fetch(const FetchRequest& request) {
    telemetry_.logEvent("manifest_fetch_started", {
        {"url", request.url},
        {"cache_policy", cachePolicyToString(request.cache_policy)}
    });

    auto start_time = std::chrono::high_resolution_clock::now();

    // Step 1: Check cache based on policy
    if (request.cache_policy == CachePolicy::CACHE_ONLY) {
        auto cached = getCached();
        if (!cached.has_value()) {
            return std::unexpected(
                Error(ErrorCode::CACHE_MISS, "No cached manifest available")
            );
        }

        // Verify cached manifest
        auto verify_result = signature_verifier_.verifyManifest(cached->manifest_json);
        if (!verify_result) {
            // Cached manifest has invalid signature - clear cache
            clearCache();
            return std::unexpected(verify_result.error());
        }

        telemetry_.logEvent("manifest_fetch_completed", {
            {"from_cache", "true"}
        });

        return Manifest::parse(cached->manifest_json);
    }

    if (request.cache_policy == CachePolicy::CACHE_OR_NETWORK) {
        auto cached = getCached();
        if (cached.has_value() && !cached->isExpired()) {
            // Try to use cache
            auto verify_result = signature_verifier_.verifyManifest(cached->manifest_json);
            if (verify_result) {
                telemetry_.logEvent("manifest_fetch_completed", {
                    {"from_cache", "true"},
                    {"cache_hit", "true"}
                });

                return Manifest::parse(cached->manifest_json);
            }
            // Invalid cache, fall through to network
        }
    }

    // Step 2: Try network fetch with conditional request
    FetchRequest network_request = request;

    if (request.cache_policy == CachePolicy::NORMAL) {
        auto cached = getCached();
        if (cached.has_value()) {
            // Add conditional request headers
            network_request.etag = cached->etag;
        }
    }

    auto fetch_result = fetchWithRetry(network_request);

    if (!fetch_result) {
        // Network failed - try cache as fallback
        if (request.cache_policy == CachePolicy::CACHE_OR_NETWORK) {
            auto cached = getCached();
            if (cached.has_value()) {
                telemetry_.logEvent("manifest_fetch_completed", {
                    {"from_cache", "true"},
                    {"network_failed", "true"}
                });

                return Manifest::parse(cached->manifest_json);
            }
        }

        telemetry_.logEvent("manifest_fetch_failed", {
            {"error", fetch_result.error().message()}
        });

        return std::unexpected(fetch_result.error());
    }

    // Step 3: Verify signature
    auto verify_result = signature_verifier_.verifyManifest(fetch_result->manifest_json);
    if (!verify_result) {
        telemetry_.logEvent("manifest_verification_failed", {
            {"error", verify_result.error().message()}
        });
        return std::unexpected(verify_result.error());
    }

    // Step 4: Save to cache
    if (fetch_result->etag.has_value()) {
        saveToCache(fetch_result->manifest_json, *fetch_result->etag);
    }

    auto end_time = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
        end_time - start_time
    );

    telemetry_.logEvent("manifest_fetch_completed", {
        {"from_cache", "false"},
        {"latency_ms", std::to_string(duration.count())}
    });

    return Manifest::parse(fetch_result->manifest_json);
}
```

### Network Fetch with Retry

```cpp
Result<FetchResult> ManifestFetcher::fetchWithRetry(const FetchRequest& request) {
    int attempt = 0;
    Error last_error(ErrorCode::UNKNOWN_ERROR);

    while (attempt < retry_config_.max_retries) {
        // Make request
        auto response_result = makeRequest(request, attempt);

        if (response_result.has_value()) {
            auto& response = *response_result;

            // Handle 304 Not Modified
            if (response.status_code == 304) {
                auto cached = getCached();
                if (cached.has_value()) {
                    telemetry_.logEvent("manifest_fetch_not_modified", {
                        {"etag", cached->etag}
                    });

                    return FetchResult{
                        .manifest_json = cached->manifest_json,
                        .from_cache = true,
                        .etag = cached->etag,
                        .latency = response.latency
                    };
                }
            }

            // Handle success
            if (response.status_code == 200) {
                auto etag = response.headers.get("ETag");

                return FetchResult{
                    .manifest_json = response.body,
                    .from_cache = false,
                    .etag = etag,
                    .latency = response.latency
                };
            }

            // Handle errors
            last_error = Error(ErrorCode::HTTP_ERROR)
                .with_context("status_code", std::to_string(response.status_code));

            // Don't retry 4xx errors (client errors are permanent)
            if (response.status_code >= 400 && response.status_code < 500) {
                telemetry_.logEvent("manifest_fetch_client_error", {
                    {"status_code", std::to_string(response.status_code)},
                    {"attempt", std::to_string(attempt)}
                });
                break;
            }
        } else {
            last_error = response_result.error();
        }

        // Check if we should retry
        if (!shouldRetry(last_error, attempt)) {
            break;
        }

        // Wait before retry
        auto backoff = calculateBackoff(attempt);

        telemetry_.logEvent("manifest_fetch_retry", {
            {"attempt", std::to_string(attempt)},
            {"backoff_ms", std::to_string(backoff.count())},
            {"error", last_error.message()}
        });

        std::this_thread::sleep_for(backoff);

        attempt++;
    }

    return std::unexpected(last_error);
}
```

### HTTP Request

```cpp
Result<HttpResponse> ManifestFetcher::makeRequest(
    const FetchRequest& request,
    int attempt) {

    // Build headers
    HttpHeaders headers;
    headers.set("User-Agent", "YourPlugin/1.0.0");
    headers.set("Accept", "application/json");

    // Conditional request headers
    if (request.etag.has_value()) {
        headers.set("If-None-Match", *request.etag);
    }

    if (request.if_modified_since.has_value()) {
        auto time_str = formatHttpDate(*request.if_modified_since);
        headers.set("If-Modified-Since", time_str);
    }

    telemetry_.logEvent("http_request_started", {
        {"url", request.url},
        {"attempt", std::to_string(attempt)}
    });

    // Make HTTP request
    try {
        auto response = http_client_->get(request.url, headers);

        telemetry_.logEvent("http_request_completed", {
            {"status_code", std::to_string(response.status_code)},
            {"latency_ms", std::to_string(response.latency.count())}
        });

        return response;

    } catch (const std::exception& e) {
        return std::unexpected(
            Error(ErrorCode::NETWORK_ERROR)
                .with_context("error", e.what())
        );
    }
}
```

### Retry Logic

```cpp
bool ManifestFetcher::shouldRetry(const Error& error, int attempt) {
    // Exhausted retries
    if (attempt >= retry_config_.max_retries - 1) {
        return false;
    }

    // Check error type
    switch (error.code) {
        // Retryable network errors
        case ErrorCode::NETWORK_UNREACHABLE:
        case ErrorCode::CONNECTION_TIMEOUT:
        case ErrorCode::DNS_RESOLUTION_FAILED:
            return true;

        // Retryable HTTP errors (5xx server errors)
        case ErrorCode::HTTP_ERROR: {
            auto status_str = error.context.find("status_code");
            if (status_str != error.context.end()) {
                int status = std::stoi(status_str->second);
                return status >= 500 && status < 600;
            }
            return false;
        }

        // Non-retryable errors
        case ErrorCode::SSL_CERTIFICATE_ERROR:
        case ErrorCode::INVALID_URL:
        default:
            return false;
    }
}

std::chrono::milliseconds ManifestFetcher::calculateBackoff(int attempt) {
    auto backoff = retry_config_.initial_backoff;

    // Exponential backoff: delay = initial * (multiplier ^ attempt)
    for (int i = 0; i < attempt; i++) {
        backoff = std::chrono::milliseconds(
            static_cast<long long>(backoff.count() * retry_config_.backoff_multiplier)
        );
    }

    // Cap at max_backoff
    if (backoff > retry_config_.max_backoff) {
        backoff = retry_config_.max_backoff;
    }

    // Add jitter (±10%) to prevent thundering herd
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_real_distribution<> jitter(0.9, 1.1);

    backoff = std::chrono::milliseconds(
        static_cast<long long>(backoff.count() * jitter(gen))
    );

    return backoff;
}
```

**Example Retry Timeline:**

```text
Attempt 0: t=0ms      (immediate)
Attempt 1: t=1000ms   (wait 1s ± 10%)
Attempt 2: t=3000ms   (wait 2s ± 10%)
Attempt 3: t=7000ms   (wait 4s ± 10%)
```

### Cache Management

```cpp
std::optional<CachedManifest> ManifestFetcher::getCached() {
    auto cache_file = cache_dir_ / "manifest_cache.json";

    if (!std::filesystem::exists(cache_file)) {
        return std::nullopt;
    }

    try {
        std::ifstream file(cache_file);
        nlohmann::json cache_json;
        file >> cache_json;

        CachedManifest cached;
        cached.manifest_json = cache_json["manifest_json"];
        cached.etag = cache_json.value("etag", "");
        cached.cached_at = cache_json["cached_at"];

        if (cache_json.contains("ttl")) {
            cached.ttl = std::chrono::seconds(cache_json["ttl"]);
        }

        return cached;

    } catch (const std::exception& e) {
        telemetry_.logEvent("cache_load_failed", {
            {"error", e.what()}
        });
        return std::nullopt;
    }
}

void ManifestFetcher::saveToCache(
    const std::string& manifest_json,
    const std::string& etag) {

    auto cache_file = cache_dir_ / "manifest_cache.json";

    // Ensure cache directory exists
    std::filesystem::create_directories(cache_dir_);

    try {
        nlohmann::json cache_json;
        cache_json["manifest_json"] = manifest_json;
        cache_json["etag"] = etag;
        cache_json["cached_at"] = std::time(nullptr);
        cache_json["ttl"] = cache_ttl_.count();

        std::ofstream file(cache_file);
        file << cache_json.dump(2);

        telemetry_.logEvent("manifest_cached", {
            {"etag", etag}
        });

    } catch (const std::exception& e) {
        telemetry_.logEvent("cache_save_failed", {
            {"error", e.what()}
        });
    }
}

void ManifestFetcher::clearCache() {
    auto cache_file = cache_dir_ / "manifest_cache.json";

    try {
        if (std::filesystem::exists(cache_file)) {
            std::filesystem::remove(cache_file);

            telemetry_.logEvent("cache_cleared");
        }
    } catch (const std::exception& e) {
        telemetry_.logEvent("cache_clear_failed", {
            {"error", e.what()}
        });
    }
}
```

---

## HTTP Client Implementation

### libcurl Implementation

```cpp
class CurlHttpClient : public IHttpClient {
public:
    CurlHttpClient() {
        curl_global_init(CURL_GLOBAL_DEFAULT);
    }

    ~CurlHttpClient() {
        curl_global_cleanup();
    }

    Result<HttpResponse> get(
        const std::string& url,
        const HttpHeaders& headers) override {

        CURL* curl = curl_easy_init();
        if (!curl) {
            return std::unexpected(
                Error(ErrorCode::HTTP_CLIENT_INIT_FAILED)
            );
        }

        // Response storage
        std::string response_body;
        HttpHeaders response_headers;

        // Set URL
        curl_easy_setopt(curl, CURLOPT_URL, url.c_str());

        // HTTPS-only settings
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYPEER, 1L);
        curl_easy_setopt(curl, CURLOPT_SSL_VERIFYHOST, 2L);
        curl_easy_setopt(curl, CURLOPT_SSLVERSION, CURL_SSLVERSION_TLSv1_2);

        // Timeout
        curl_easy_setopt(curl, CURLOPT_TIMEOUT, 10L);
        curl_easy_setopt(curl, CURLOPT_CONNECTTIMEOUT, 5L);

        // Follow redirects (max 5)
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

        // Response body callback
        curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, WriteCallback);
        curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response_body);

        // Response header callback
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
            .body = response_body,
            .latency = latency
        };
    }

private:
    static size_t WriteCallback(
        void* contents,
        size_t size,
        size_t nmemb,
        void* userp) {

        size_t total_size = size * nmemb;
        auto* body = static_cast<std::string*>(userp);
        body->append(static_cast<char*>(contents), total_size);
        return total_size;
    }

    static size_t HeaderCallback(
        char* buffer,
        size_t size,
        size_t nitems,
        void* userp) {

        size_t total_size = size * nitems;
        auto* headers = static_cast<HttpHeaders*>(userp);

        std::string header(buffer, total_size);

        // Parse "Key: Value\r\n"
        auto colon_pos = header.find(':');
        if (colon_pos != std::string::npos) {
            std::string key = header.substr(0, colon_pos);
            std::string value = header.substr(colon_pos + 1);

            // Trim whitespace
            key.erase(0, key.find_first_not_of(" \t"));
            key.erase(key.find_last_not_of(" \t\r\n") + 1);
            value.erase(0, value.find_first_not_of(" \t"));
            value.erase(value.find_last_not_of(" \t\r\n") + 1);

            headers->set(key, value);
        }

        return total_size;
    }

    ErrorCode curlErrorToErrorCode(CURLcode code) {
        switch (code) {
            case CURLE_COULDNT_RESOLVE_HOST:
                return ErrorCode::DNS_RESOLUTION_FAILED;
            case CURLE_OPERATION_TIMEDOUT:
                return ErrorCode::CONNECTION_TIMEOUT;
            case CURLE_COULDNT_CONNECT:
                return ErrorCode::NETWORK_UNREACHABLE;
            case CURLE_SSL_CONNECT_ERROR:
            case CURLE_SSL_CERTPROBLEM:
            case CURLE_SSL_CIPHER:
                return ErrorCode::SSL_CERTIFICATE_ERROR;
            default:
                return ErrorCode::NETWORK_ERROR;
        }
    }
};
```

**libcurl Configuration:**

- `CURLOPT_SSL_VERIFYPEER` - Verify server certificate
- `CURLOPT_SSL_VERIFYHOST` - Verify server hostname matches certificate
- `CURLOPT_SSLVERSION` - Require TLS 1.2+
- `CURLOPT_FOLLOWLOCATION` - Follow HTTP redirects
- `CURLOPT_TIMEOUT` - Total request timeout
- `CURLOPT_CONNECTTIMEOUT` - Connection timeout

---

## Testing Strategy

### Unit Tests

```cpp
// Mock HTTP client for testing
class MockHttpClient : public IHttpClient {
public:
    MOCK_METHOD(Result<HttpResponse>, get,
                (const std::string&, const HttpHeaders&), (override));
};

class ManifestFetcherTest : public ::testing::Test {
protected:
    void SetUp() override {
        mock_http_client_ = std::make_unique<MockHttpClient>();
        signature_verifier_ = std::make_unique<SignatureVerifier>(
            PublicKeyStore::createDefault()
        );

        temp_dir_ = createTempDirectory();

        fetcher_ = std::make_unique<ManifestFetcher>(
            std::move(mock_http_client_),
            *signature_verifier_,
            temp_dir_
        );
    }

    std::unique_ptr<MockHttpClient> mock_http_client_;
    std::unique_ptr<SignatureVerifier> signature_verifier_;
    std::unique_ptr<ManifestFetcher> fetcher_;
    std::filesystem::path temp_dir_;
};

// Test: Successful fetch
TEST_F(ManifestFetcherTest, SuccessfulFetch) {
    std::string manifest_json = createValidSignedManifest();

    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce(Return(HttpResponse{
            .status_code = 200,
            .headers = HttpHeaders(),
            .body = manifest_json,
            .latency = std::chrono::milliseconds(100)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher_->fetch(request);

    ASSERT_TRUE(result.has_value());
    EXPECT_EQ(result->schema_version, "1.0.0");
}

// Test: Cache hit with ETag
TEST_F(ManifestFetcherTest, CacheHitWithETag) {
    std::string manifest_json = createValidSignedManifest();

    // First fetch - hits network
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce(Return(HttpResponse{
            .status_code = 200,
            .headers = HttpHeaders{{"ETag", "\"abc123\""}},
            .body = manifest_json,
            .latency = std::chrono::milliseconds(100)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NORMAL
    };

    auto result1 = fetcher_->fetch(request);
    ASSERT_TRUE(result1.has_value());

    // Second fetch - returns 304 Not Modified
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce([](const std::string& url, const HttpHeaders& headers) {
            // Verify If-None-Match header was sent
            EXPECT_EQ(headers.get("If-None-Match").value(), "\"abc123\"");

            return HttpResponse{
                .status_code = 304,
                .headers = HttpHeaders(),
                .body = "",
                .latency = std::chrono::milliseconds(50)
            };
        });

    auto result2 = fetcher_->fetch(request);
    ASSERT_TRUE(result2.has_value());
    EXPECT_EQ(result2->schema_version, "1.0.0");
}

// Test: Retry on network error
TEST_F(ManifestFetcherTest, RetryOnNetworkError) {
    std::string manifest_json = createValidSignedManifest();

    // First two attempts fail, third succeeds
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce(Return(std::unexpected(
            Error(ErrorCode::CONNECTION_TIMEOUT)
        )))
        .WillOnce(Return(std::unexpected(
            Error(ErrorCode::CONNECTION_TIMEOUT)
        )))
        .WillOnce(Return(HttpResponse{
            .status_code = 200,
            .headers = HttpHeaders(),
            .body = manifest_json,
            .latency = std::chrono::milliseconds(100)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher_->fetch(request);

    ASSERT_TRUE(result.has_value());
}

// Test: No retry on 4xx errors
TEST_F(ManifestFetcherTest, NoRetryOn4xxErrors) {
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .Times(1)  // Should only try once
        .WillOnce(Return(HttpResponse{
            .status_code = 404,
            .headers = HttpHeaders(),
            .body = "Not Found",
            .latency = std::chrono::milliseconds(50)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher_->fetch(request);

    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::HTTP_ERROR);
}

// Test: Retry on 5xx errors
TEST_F(ManifestFetcherTest, RetryOn5xxErrors) {
    std::string manifest_json = createValidSignedManifest();

    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce(Return(HttpResponse{
            .status_code = 503,  // Service Unavailable
            .headers = HttpHeaders(),
            .body = "Service Unavailable",
            .latency = std::chrono::milliseconds(50)
        }))
        .WillOnce(Return(HttpResponse{
            .status_code = 200,
            .headers = HttpHeaders(),
            .body = manifest_json,
            .latency = std::chrono::milliseconds(100)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher_->fetch(request);

    ASSERT_TRUE(result.has_value());
}

// Test: Offline mode uses cache
TEST_F(ManifestFetcherTest, OfflineModeUsesCache) {
    std::string manifest_json = createValidSignedManifest();

    // Save to cache first
    fetcher_->saveToCache(manifest_json, "\"etag123\"");

    // No network calls expected
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .Times(0);

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::CACHE_ONLY
    };

    auto result = fetcher_->fetch(request);

    ASSERT_TRUE(result.has_value());
}

// Test: Cache fallback on network failure
TEST_F(ManifestFetcherTest, CacheFallbackOnNetworkFailure) {
    std::string manifest_json = createValidSignedManifest();

    // Save to cache first
    fetcher_->saveToCache(manifest_json, "\"etag123\"");

    // Network fails
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .Times(3)  // Max retries
        .WillRepeatedly(Return(std::unexpected(
            Error(ErrorCode::NETWORK_UNREACHABLE)
        )));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::CACHE_OR_NETWORK
    };

    auto result = fetcher_->fetch(request);

    // Should fall back to cache
    ASSERT_TRUE(result.has_value());
}

// Test: Signature verification failure
TEST_F(ManifestFetcherTest, SignatureVerificationFailure) {
    std::string invalid_manifest = createInvalidSignedManifest();

    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce(Return(HttpResponse{
            .status_code = 200,
            .headers = HttpHeaders(),
            .body = invalid_manifest,
            .latency = std::chrono::milliseconds(100)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher_->fetch(request);

    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::SIGNATURE_INVALID);
}

// Test: Cache expiration
TEST_F(ManifestFetcherTest, CacheExpiration) {
    std::string old_manifest = createValidSignedManifest();
    std::string new_manifest = createValidSignedManifest("1.5.0");

    // Save old manifest to cache with short TTL
    fetcher_->setCacheTTL(std::chrono::seconds(1));
    fetcher_->saveToCache(old_manifest, "\"old_etag\"");

    // Wait for cache to expire
    std::this_thread::sleep_for(std::chrono::seconds(2));

    // Should fetch from network (not use expired cache)
    EXPECT_CALL(*mock_http_client_, get(_, _))
        .WillOnce(Return(HttpResponse{
            .status_code = 200,
            .headers = HttpHeaders{{"ETag", "\"new_etag\""}},
            .body = new_manifest,
            .latency = std::chrono::milliseconds(100)
        }));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::CACHE_OR_NETWORK
    };

    auto result = fetcher_->fetch(request);

    ASSERT_TRUE(result.has_value());
}
```

### Integration Tests

```cpp
// Test with real HTTP client (against test server)
TEST(ManifestFetcherIntegration, RealNetworkFetch) {
    // Start local test server
    TestServer server(8080);
    server.serveManifest(createValidSignedManifest());

    auto http_client = std::make_unique<CurlHttpClient>();
    auto signature_verifier = SignatureVerifier(PublicKeyStore::createDefault());
    auto temp_dir = createTempDirectory();

    ManifestFetcher fetcher(
        std::move(http_client),
        signature_verifier,
        temp_dir
    );

    FetchRequest request{
        .url = "http://localhost:8080/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher.fetch(request);

    ASSERT_TRUE(result.has_value());
}

// Test retry backoff timing
TEST(ManifestFetcherIntegration, RetryBackoffTiming) {
    auto mock_http_client = std::make_unique<MockHttpClient>();
    auto signature_verifier = SignatureVerifier(PublicKeyStore::createDefault());
    auto temp_dir = createTempDirectory();

    RetryConfig retry_config{
        .max_retries = 3,
        .initial_backoff = std::chrono::milliseconds(100),
        .backoff_multiplier = 2.0
    };

    ManifestFetcher fetcher(
        std::move(mock_http_client),
        signature_verifier,
        temp_dir
    );
    fetcher.setRetryConfig(retry_config);

    // All requests fail
    EXPECT_CALL(*mock_http_client, get(_, _))
        .Times(3)
        .WillRepeatedly(Return(std::unexpected(
            Error(ErrorCode::CONNECTION_TIMEOUT)
        )));

    FetchRequest request{
        .url = "https://updates.example.com/manifest.json",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto start = std::chrono::high_resolution_clock::now();
    auto result = fetcher.fetch(request);
    auto end = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

    // Should take approximately: 100ms + 200ms = 300ms (plus jitter)
    EXPECT_GT(duration.count(), 250);
    EXPECT_LT(duration.count(), 400);
}

// Test HTTPS certificate validation
TEST(ManifestFetcherIntegration, HttpsCertificateValidation) {
    auto http_client = std::make_unique<CurlHttpClient>();
    auto signature_verifier = SignatureVerifier(PublicKeyStore::createDefault());
    auto temp_dir = createTempDirectory();

    ManifestFetcher fetcher(
        std::move(http_client),
        signature_verifier,
        temp_dir
    );

    // Try to fetch from site with invalid certificate
    FetchRequest request{
        .url = "https://expired.badssl.com/",
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto result = fetcher.fetch(request);

    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(result.error().code, ErrorCode::SSL_CERTIFICATE_ERROR);
}
```

---

## Error Handling

### Error Codes

```cpp
enum class ErrorCode {
    // Network errors
    NETWORK_UNREACHABLE,
    DNS_RESOLUTION_FAILED,
    CONNECTION_TIMEOUT,
    SSL_CERTIFICATE_ERROR,
    NETWORK_ERROR,

    // HTTP errors
    HTTP_ERROR,
    HTTP_CLIENT_INIT_FAILED,

    // Cache errors
    CACHE_MISS,
    CACHE_LOAD_FAILED,
    CACHE_SAVE_FAILED,

    // Validation errors
    SIGNATURE_INVALID,
    MANIFEST_PARSE_ERROR,

    // Other
    INVALID_URL,
    UNKNOWN_ERROR
};
```

### User-Friendly Error Messages

```cpp
std::string getUserFriendlyError(const Error& error) {
    switch (error.code) {
        case ErrorCode::NETWORK_UNREACHABLE:
            return "Unable to connect to update server. Please check your internet connection.";

        case ErrorCode::DNS_RESOLUTION_FAILED:
            return "Could not reach update server. Please check your DNS settings.";

        case ErrorCode::CONNECTION_TIMEOUT:
            return "Connection to update server timed out. Please try again later.";

        case ErrorCode::SSL_CERTIFICATE_ERROR:
            return "Could not verify the security of the update server. "
                   "Your system clock may be incorrect, or your connection may not be secure.";

        case ErrorCode::HTTP_ERROR: {
            auto status = error.context.find("status_code");
            if (status != error.context.end()) {
                int code = std::stoi(status->second);
                if (code == 404) {
                    return "Update manifest not found. Please check for plugin updates manually.";
                }
                if (code >= 500) {
                    return "Update server is temporarily unavailable. Please try again later.";
                }
            }
            return "Update server returned an error. Please try again later.";
        }

        case ErrorCode::SIGNATURE_INVALID:
            return "Update verification failed. This may indicate a security issue. "
                   "Please contact support if this persists.";

        case ErrorCode::CACHE_MISS:
            return "No cached updates available. Please connect to the internet to check for updates.";

        default:
            return "Failed to check for updates. Please try again later.";
    }
}
```

---

## Usage Examples

### In UpdateClient

```cpp
class UpdateClient {
private:
    ManifestFetcher manifest_fetcher_;

public:
    Result<UpdateCheckResult> checkForUpdate() {
        // Build fetch request
        FetchRequest request{
            .url = config_.manifest_url,
            .cache_policy = CachePolicy::CACHE_OR_NETWORK,
            .timeout = std::chrono::milliseconds(10000)
        };

        // Fetch and verify manifest
        auto manifest_result = manifest_fetcher_.fetch(request);

        if (!manifest_result) {
            // Log error
            telemetry_.logEvent("update_check_failed", {
                {"error", manifest_result.error().message()}
            });

            // Show user-friendly error
            if (ui_controller_.isWindowOpen()) {
                ui_controller_.showError(
                    getUserFriendlyError(manifest_result.error())
                );
            }

            return std::unexpected(manifest_result.error());
        }

        // Evaluate rollout
        UserContext context = buildUserContext();
        RolloutEvaluator evaluator(*manifest_result, context);

        return evaluator.evaluate();
    }

    Result<void> forceRefresh() {
        // Clear cache and fetch fresh manifest
        manifest_fetcher_.clearCache();

        FetchRequest request{
            .url = config_.manifest_url,
            .cache_policy = CachePolicy::NO_CACHE
        };

        auto manifest_result = manifest_fetcher_.fetch(request);

        if (!manifest_result) {
            return std::unexpected(manifest_result.error());
        }

        return {};
    }
};
```

### Periodic Background Checks

```cpp
class UpdateScheduler {
private:
    ManifestFetcher& manifest_fetcher_;

    void performBackgroundCheck() {
        // Use cache-friendly policy for background checks
        FetchRequest request{
            .url = config_.manifest_url,
            .cache_policy = CachePolicy::CACHE_OR_NETWORK,
            .timeout = std::chrono::milliseconds(5000)  // Shorter timeout
        };

        auto manifest_result = manifest_fetcher_.fetch(request);

        if (!manifest_result) {
            // Don't show errors for background checks
            telemetry_.logEvent("background_check_failed", {
                {"error", manifest_result.error().message()}
            });
            return;
        }

        // Check if update available
        // ...
    }
};
```

### Manual Update Check

```cpp
void Plugin::onCheckForUpdatesButtonClicked() {
    ui_controller_.showSpinner("Checking for updates...");

    // Force fresh check (no cache)
    FetchRequest request{
        .url = config_.manifest_url,
        .cache_policy = CachePolicy::NO_CACHE
    };

    auto manifest_result = manifest_fetcher_.fetch(request);

    ui_controller_.hideSpinner();

    if (!manifest_result) {
        ui_controller_.showError(
            getUserFriendlyError(manifest_result.error())
        );
        return;
    }

    // Check if update available
    // ...
}
```

---

## Configuration

### Manifest URL

```cpp
struct UpdateConfig {
    std::string manifest_url;  // "https://updates.yourplugin.com/manifest.json"
    std::filesystem::path cache_dir;
    std::chrono::seconds cache_ttl{3600};  // 1 hour
    RetryConfig retry_config;
};

// Different URLs per channel
std::string getManifestUrl(Channel channel) {
    switch (channel) {
        case Channel::STABLE:
            return "https://updates.yourplugin.com/stable/manifest.json";
        case Channel::BETA:
            return "https://updates.yourplugin.com/beta/manifest.json";
    }
}
```

### Platform-Specific Cache Directories

```cpp
std::filesystem::path getCacheDirectory() {
    #ifdef __APPLE__
        // macOS: ~/Library/Caches/YourPlugin/
        auto home = std::getenv("HOME");
        return std::filesystem::path(home) / "Library" / "Caches" / "YourPlugin";
    #elif _WIN32
        // Windows: %LOCALAPPDATA%\YourPlugin\Cache\
        auto local_appdata = std::getenv("LOCALAPPDATA");
        return std::filesystem::path(local_appdata) / "YourPlugin" / "Cache";
    #elif __linux__
        // Linux: ~/.cache/yourplugin/
        auto home = std::getenv("HOME");
        return std::filesystem::path(home) / ".cache" / "yourplugin";
    #endif
}
```

---

## Key Features Summary

✅ **HTTPS-only** - Secure transport with certificate validation
✅ **Smart caching** - ETag support, TTL-based expiration
✅ **Retry logic** - Exponential backoff with jitter
✅ **Offline mode** - Falls back to cache when network unavailable
✅ **Conditional requests** - Saves bandwidth with 304 Not Modified
✅ **Signature verification** - Integrates with SignatureVerifier
✅ **Configurable** - Timeouts, retries, cache TTL all customizable
✅ **Cross-platform** - libcurl works on macOS, Windows, Linux
✅ **Testable** - Abstract IHttpClient for easy mocking
✅ **Observable** - Telemetry for every network operation

---

## Implementation Checklist

- [ ] Install libcurl dependency (≥7.70.0)
- [ ] Implement `IHttpClient` interface
- [ ] Implement `CurlHttpClient` with HTTPS settings
- [ ] Implement `HttpHeaders` and `HttpResponse` structures
- [ ] Implement `CachedManifest` structure
- [ ] Implement `ManifestFetcher` class
- [ ] Implement `fetch()` method with cache logic
- [ ] Implement `fetchWithRetry()` with exponential backoff
- [ ] Implement `makeRequest()` with conditional headers
- [ ] Implement `shouldRetry()` logic
- [ ] Implement `calculateBackoff()` with jitter
- [ ] Implement cache management (getCached, saveToCache, clearCache)
- [ ] Implement platform-specific cache directories
- [ ] Write unit tests with MockHttpClient
- [ ] Write integration tests with real HTTP client
- [ ] Test network failure scenarios
- [ ] Test retry backoff timing
- [ ] Test cache expiration
- [ ] Test HTTPS certificate validation
- [ ] Add telemetry events
- [ ] Document configuration options

---

## Dependencies

- **libcurl** ≥ 7.70.0 - Cross-platform HTTP client with HTTPS support
- **nlohmann/json** - JSON parsing for cache storage
- **SignatureVerifier** (from Priority 4.2) - Manifest signature verification

---

## CMakeLists.txt Integration

```cmake
find_package(CURL REQUIRED)

target_link_libraries(plugin_updater
    PRIVATE
        CURL::libcurl
)

target_include_directories(plugin_updater
    PRIVATE
        ${CURL_INCLUDE_DIRS}
)
```

---

## Next Component

**Downloader** - Downloads update packages with:

- Resumable downloads (handle interruptions)
- Progress tracking (for UI feedback)
- Checksum verification (SHA-256)
- Signature verification (using SignatureVerifier)
- Large file support (streaming, not loading into memory)

It will also use libcurl and integrate with the SignatureVerifier.

Ready to continue?
