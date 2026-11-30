# Priority 4: Client Implementation - Decision Document

## Project Context

Cross-platform DAW plugin (C++/iPlug2) with secure update system. Building on completed designs for Security (P1), Rollout Logic (P2), and Telemetry (P3).

## Overview

The client-side update system runs inside your plugin and orchestrates:

1. Checking for updates (secure manifest fetching)
2. Downloading update packages (with verification)
3. Running the installer (the `.pkg`/`.exe`/`.tar.gz` we just designed)
4. Reporting telemetry back to GCP

**Key Constraint:** This runs in a DAW plugin, so it must be:

- **Non-blocking** (can't freeze the DAW)
- **Lightweight** (minimal CPU/memory)
- **Crash-safe** (plugin crashes shouldn't break updates)
- **Thread-safe** (DAW may call plugin from audio thread)

---

## Architecture Overview

### Component Diagram

```ASCII
┌─────────────────────────────────────────────────────────────┐
│                        Plugin UI                            │
│  (User clicks "Check for Updates")                          │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                   UpdateManager                             │
│  - Orchestrates update flow                                 │
│  - Manages state (checking, downloading, ready)             │
│  - Exposes simple API to UI                                 │
└───┬──────────────┬──────────────┬───────────────┬───────────┘
    │              │              │               │
    ▼              ▼              ▼               ▼
┌─────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐
│ Update  │  │ Update   │  │ Update   │  │  Telemetry  │
│ Checker │  │Downloader│  │Installer │  │   Reporter  │
└─────────┘  └──────────┘  └──────────┘  └─────────────┘
    │              │              │               │
    ▼              ▼              ▼               ▼
┌─────────────────────────────────────────────────────────────┐
│                    HTTP Client (libcurl)                    │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│              Crypto Library (libsodium - Ed25519)           │
└─────────────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────────────┐
│             File System (downloads, backups, state)         │
└─────────────────────────────────────────────────────────────┘
```

---

## Component 1: UpdateManager

**Responsibility:** High-level orchestration and state management

### Class Interface

```cpp
// UpdateManager.h
#pragma once
#include <memory>
#include <string>
#include <functional>
#include "UpdateTypes.h"

namespace YourPlugin {
namespace Update {

// State machine for updates
enum class UpdateState {
    Idle,              // No update activity
    Checking,          // Checking for updates
    UpdateAvailable,   // Update found, ready to download
    Downloading,       // Downloading update package
    DownloadComplete,  // Download finished, ready to install
    Installing,        // Installing update
    InstallComplete,   // Update installed successfully
    Error              // Something went wrong
};

// Callbacks for UI updates
using StateChangeCallback = std::function<void(UpdateState, const std::string&)>;
using ProgressCallback = std::function<void(float progress, int64_t bytesDownloaded, int64_t totalBytes)>;

class UpdateManager {
public:
    UpdateManager();
    ~UpdateManager();

    // Initialize with plugin version and channel
    void Initialize(const std::string& currentVersion,
                   UpdateChannel channel = UpdateChannel::Stable);

    // Check for updates (async, non-blocking)
    void CheckForUpdates(StateChangeCallback onStateChange);

    // Download available update
    void DownloadUpdate(ProgressCallback onProgress,
                       StateChangeCallback onComplete);

    // Install downloaded update
    // Returns true if install started, false if failed
    bool InstallUpdate();

    // Cancel ongoing operation
    void Cancel();

    // Get current state
    UpdateState GetState() const;

    // Get available update info (if any)
    std::optional<UpdateInfo> GetAvailableUpdate() const;

    // Get last error message
    std::string GetLastError() const;

    // Schedule automatic update check (on plugin load)
    void ScheduleBackgroundCheck(std::chrono::hours interval = std::chrono::hours(24));

private:
    class Impl; // PIMPL pattern for clean API
    std::unique_ptr<Impl> impl_;
};

} // namespace Update
} // namespace YourPlugin
```

### State Machine

```ASCII
         CheckForUpdates()
Idle ────────────────────────→ Checking
  ↑                                │
  │                                ├─→ [No Update] ──→ Idle
  │                                │
  │                                ├─→ [Update Found] ──→ UpdateAvailable
  │                                │                          │
  │                                ├─→ [Error] ──────────────┐│
  │                                                           ││
  │                             DownloadUpdate()             ││
  │                      ←──────────────────────────────────┘│
  │                      │                                    │
  │                      ▼                                    │
  │                  Downloading                              │
  │                      │                                    │
  │                      ├─→ [Complete] ──→ DownloadComplete │
  │                      │                        │           │
  │                      ├─→ [Error] ─────────────┼──────────┘
  │                                               │
  │                          InstallUpdate()      │
  │                      ←────────────────────────┘
  │                      │
  │                      ▼
  │                  Installing
  │                      │
  │                      ├─→ [Success] ──→ InstallComplete
  │                      │
  └──────────────────────┴─→ [Error] ──→ Error
                                          │
                                          └─→ Idle (after user dismisses)
```

---

## Component 2: UpdateChecker

**Responsibility:** Fetch and verify the signed manifest, determine if update available

### UpdateChecker Class Interface

```cpp
// UpdateChecker.h
#pragma once
#include <string>
#include <optional>
#include "UpdateTypes.h"

namespace YourPlugin {
namespace Update {

class UpdateChecker {
public:
    UpdateChecker(const std::string& manifestUrl,
                 const std::string& publicKeyBase64);

    // Check for updates (blocking, call from background thread)
    Result<UpdateInfo> CheckForUpdate(const std::string& currentVersion,
                                      const std::string& platform,
                                      UpdateChannel channel);

private:
    // Fetch manifest from server
    Result<std::string> FetchManifest();

    // Verify Ed25519 signature
    Result<Manifest> VerifyAndParseManifest(const std::string& json);

    // Compare versions
    bool IsNewerVersion(const std::string& current, const std::string& available);

    // Check if user eligible for rollout
    bool IsEligibleForRollout(int rolloutPercentage);

    std::string manifestUrl_;
    std::string publicKey_;
    std::unique_ptr<class HttpClient> http_;
};

} // namespace Update
} // namespace YourPlugin
```

### Data Flow

```ASCII
1. UpdateChecker::CheckForUpdate()
   │
   ├─→ FetchManifest()
   │   └─→ HTTP GET https://updates.yourplugin.com/manifest.json
   │       Returns: {"manifest": {...}, "signature": "...", "signed_at": "..."}
   │
   ├─→ VerifyAndParseManifest()
   │   ├─→ Extract signature
   │   ├─→ Verify Ed25519 signature with embedded public key
   │   ├─→ Parse manifest JSON
   │   └─→ Return Manifest struct
   │
   ├─→ Check current platform and channel
   │   └─→ manifest.channels["stable"].platforms["macos"]
   │
   ├─→ IsNewerVersion()
   │   └─→ Compare semver: "1.0.0" vs "1.1.0"
   │
   ├─→ IsEligibleForRollout()
   │   ├─→ Hash user ID (deterministic)
   │   ├─→ Check if hash % 100 < rolloutPercentage
   │   └─→ Return true/false
   │
   └─→ Return UpdateInfo{version, downloadUrl, sha256, size}
```

### Version Comparison

Use semantic versioning:

```cpp
struct Version {
    int major;
    int minor;
    int patch;

    static Version Parse(const std::string& versionStr);
    bool operator<(const Version& other) const;
    bool operator>(const Version& other) const;
};

// Example:
// "1.2.3" < "1.2.4"  → true
// "1.2.3" < "1.3.0"  → true
// "1.2.3" < "2.0.0"  → true
```

### Rollout Eligibility

```cpp
bool UpdateChecker::IsEligibleForRollout(int rolloutPercentage) {
    // Use deterministic user ID (machine ID or plugin instance ID)
    std::string userId = GetMachineId(); // e.g., "AB:CD:EF:01:23:45"

    // Hash to get consistent 0-99 bucket
    uint32_t hash = XXHash32(userId);
    int bucket = hash % 100;

    // If rollout is 25%, users in buckets 0-24 get update
    return bucket < rolloutPercentage;
}
```

This ensures:

- Same user always gets same result (deterministic)
- Users stay in same bucket across checks (no flapping)
- Graduated rollout works correctly

---

## Component 3: UpdateDownloader

**Responsibility:** Download update package, verify SHA-256, handle partial downloads

### UpdateDownloader Class Interface

```cpp
// UpdateDownloader.h
#pragma once
#include <string>
#include <functional>
#include "UpdateTypes.h"

namespace YourPlugin {
namespace Update {

using DownloadProgressCallback = std::function<void(float, int64_t, int64_t)>;

class UpdateDownloader {
public:
    UpdateDownloader();

    // Download update package (blocking, call from background thread)
    Result<std::filesystem::path> DownloadUpdate(
        const UpdateInfo& updateInfo,
        const std::filesystem::path& downloadDir,
        DownloadProgressCallback onProgress);

    // Cancel ongoing download
    void Cancel();

private:
    // Download file with resume support
    Result<void> DownloadFile(const std::string& url,
                             const std::filesystem::path& destination,
                             DownloadProgressCallback onProgress);

    // Verify SHA-256 hash
    Result<void> VerifyHash(const std::filesystem::path& file,
                           const std::string& expectedSha256);

    std::unique_ptr<class HttpClient> http_;
    std::atomic<bool> cancelled_{false};
};

} // namespace Update
} // namespace YourPlugin
```

### Download Flow

```ASCII
1. UpdateDownloader::DownloadUpdate()
   │
   ├─→ Create download directory
   │   ~/.config/yourplugin/downloads/
   │
   ├─→ DownloadFile()
   │   ├─→ HTTP GET updateInfo.downloadUrl
   │   ├─→ Stream to temp file: YourPlugin-1.1.0.pkg.tmp
   │   ├─→ Call onProgress() periodically
   │   ├─→ Check cancelled_ flag
   │   └─→ Rename to: YourPlugin-1.1.0.pkg
   │
   ├─→ VerifyHash()
   │   ├─→ Compute SHA-256 of downloaded file
   │   ├─→ Compare with updateInfo.sha256
   │   └─→ Return Error if mismatch
   │
   └─→ Return path to verified package
```

### Resume Support

For large downloads, support resuming:

```cpp
Result<void> UpdateDownloader::DownloadFile(
    const std::string& url,
    const std::filesystem::path& destination,
    DownloadProgressCallback onProgress) {

    auto tempFile = destination;
    tempFile += ".tmp";

    // Check if partial download exists
    int64_t resumeFrom = 0;
    if (std::filesystem::exists(tempFile)) {
        resumeFrom = std::filesystem::file_size(tempFile);
    }

    // HTTP GET with Range header
    http_->SetHeader("Range", "bytes=" + std::to_string(resumeFrom) + "-");

    // Download with progress callbacks
    auto result = http_->DownloadToFile(url, tempFile,
        [&](int64_t downloaded, int64_t total) {
            if (cancelled_) return false; // Stop download

            float progress = static_cast<float>(resumeFrom + downloaded) /
                           static_cast<float>(resumeFrom + total);
            onProgress(progress, resumeFrom + downloaded, resumeFrom + total);
            return true; // Continue
        });

    if (!result.ok()) return result.error();

    // Atomic rename
    std::filesystem::rename(tempFile, destination);
    return Result<void>::Ok();
}
```

---

## Component 4: UpdateInstaller

**Responsibility:** Run the platform-specific installer we designed earlier

### UpdateInstaller Class Interface

```cpp
// UpdateInstaller.h
#pragma once
#include <string>
#include <filesystem>
#include "UpdateTypes.h"

namespace YourPlugin {
namespace Update {

class UpdateInstaller {
public:
    UpdateInstaller();

    // Install update package
    // This will run the .pkg/.exe/.tar.gz installer
    Result<void> InstallUpdate(const std::filesystem::path& packagePath,
                              bool silent = true);

    // Check if installation requires DAW restart
    bool RequiresRestart() const { return true; } // Always true for plugins

private:
    // Platform-specific install
    Result<void> InstallMacOS(const std::filesystem::path& pkgPath, bool silent);
    Result<void> InstallWindows(const std::filesystem::path& exePath, bool silent);
    Result<void> InstallLinux(const std::filesystem::path& tarPath, bool silent);

    // Wait for installer to complete
    Result<void> WaitForInstaller(int processId, std::chrono::seconds timeout);
};

} // namespace Update
} // namespace YourPlugin
```

### Installation Flow

```ASCII
1. UpdateInstaller::InstallUpdate()
   │
   ├─→ Detect platform (macOS/Windows/Linux)
   │
   ├─→ [macOS] InstallMacOS()
   │   ├─→ Build installer command:
   │   │   installer -pkg YourPlugin-1.1.0.pkg \
   │   │            -target CurrentUserHomeDirectory \
   │   │            -verbose
   │   ├─→ Fork process to run installer
   │   ├─→ Detach from parent (plugin process)
   │   └─→ Return immediately (don't wait)
   │
   ├─→ [Windows] InstallWindows()
   │   ├─→ Build installer command:
   │   │   YourPlugin-Setup-1.1.0.exe /S
   │   ├─→ CreateProcess with DETACHED_PROCESS flag
   │   └─→ Return immediately
   │
   └─→ [Linux] InstallLinux()
       ├─→ Extract tarball to temp
       ├─→ Run install.sh --silent
       └─→ Return immediately
```

### Critical Design Decision: Detached Installation

**Problem:** Plugin is running inside the DAW. Installer needs to replace the plugin files, but they're currently in use (locked by OS).

**Solution:** Launch installer as detached process, then plugin exits/unloads.

```cpp
Result<void> UpdateInstaller::InstallMacOS(
    const std::filesystem::path& pkgPath,
    bool silent) {

    // Build command
    std::vector<std::string> args = {
        "/usr/sbin/installer",
        "-pkg", pkgPath.string(),
        "-target", "CurrentUserHomeDirectory"
    };

    if (silent) {
        args.push_back("-verbose");
    }

    // Fork and detach
    pid_t pid = fork();
    if (pid == 0) {
        // Child process: run installer
        setsid(); // Create new session (detach from parent)
        execvp(args[0].c_str(), ...); // Run installer
        _exit(1); // Should never reach here
    } else if (pid > 0) {
        // Parent process: return immediately
        // Don't wait for installer to finish!
        return Result<void>::Ok();
    } else {
        return Result<void>::Error("Failed to fork");
    }
}
```

**Key insight:** The installer runs AFTER the plugin unloads. The pre-install script we created handles backing up the old version.

---

## Component 5: TelemetryReporter

**Responsibility:** Report update metrics to GCP (from Priority 3 design)

### TelemetryReporter Class Interface

```cpp
// TelemetryReporter.h
#pragma once
#include <string>
#include "UpdateTypes.h"

namespace YourPlugin {
namespace Update {

enum class TelemetryEvent {
    UpdateCheckStarted,
    UpdateCheckCompleted,
    UpdateCheckFailed,
    UpdateAvailable,
    DownloadStarted,
    DownloadCompleted,
    DownloadFailed,
    InstallStarted,
    InstallCompleted,
    InstallFailed
};

class TelemetryReporter {
public:
    TelemetryReporter(const std::string& apiEndpoint);

    // Report event (non-blocking, queued)
    void ReportEvent(TelemetryEvent event,
                    const std::string& version,
                    const std::map<std::string, std::string>& metadata = {});

    // Flush queued events
    void Flush();

private:
    void SendEvent(const std::string& eventJson);

    std::string apiEndpoint_;
    std::queue<std::string> eventQueue_;
    std::thread workerThread_;
};

} // namespace Update
} // namespace YourPlugin
```

### Event Payload

```json
{
  "event_type": "update_download_completed",
  "timestamp": "2025-10-07T12:34:56Z",
  "user_id": "hashed-machine-id",
  "plugin_version": "1.0.0",
  "target_version": "1.1.0",
  "platform": "macos",
  "daw": "Logic Pro",
  "metadata": {
    "download_size_bytes": 15728640,
    "download_duration_ms": 3421,
    "rollout_percentage": 25
  }
}
```

This feeds into your BigQuery analytics from Priority 3.

---

## Integration with iPlug2

### Initialization (in Plugin Constructor)

```cpp
// YourPlugin.cpp
#include "UpdateManager.h"

YourPlugin::YourPlugin(const InstanceInfo& info)
  : Plugin(info, MakeConfig(kNumParams, kNumPresets)) {

    // Initialize update system
    updateManager_ = std::make_unique<Update::UpdateManager>();
    updateManager_->Initialize(
        PLUGIN_VERSION,  // "1.0.0"
        Update::UpdateChannel::Stable
    );

    // Schedule background check (once per day)
    updateManager_->ScheduleBackgroundCheck(std::chrono::hours(24));
}
```

### UI Integration

```cpp
// In your UI code (web view or native)

// Button: "Check for Updates"
void OnCheckForUpdatesClicked() {
    updateManager_->CheckForUpdates([this](UpdateState state, const std::string& message) {
        switch (state) {
            case UpdateState::Checking:
                ShowNotification("Checking for updates...");
                break;

            case UpdateState::UpdateAvailable: {
                auto info = updateManager_->GetAvailableUpdate();
                std::string msg = "Version " + info->version + " is available!";
                ShowUpdateDialog(msg, info->releaseNotes);
                break;
            }

            case UpdateState::Idle:
                ShowNotification("You're up to date!");
                break;

            case UpdateState::Error:
                ShowError("Failed to check for updates: " + updateManager_->GetLastError());
                break;
        }
    });
}

// User clicks "Download Update"
void OnDownloadUpdateClicked() {
    updateManager_->DownloadUpdate(
        // Progress callback
        [this](float progress, int64_t downloaded, int64_t total) {
            UpdateProgressBar(progress);
            UpdateStatusText(FormatBytes(downloaded) + " / " + FormatBytes(total));
        },
        // Completion callback
        [this](UpdateState state, const std::string& message) {
            if (state == UpdateState::DownloadComplete) {
                ShowInstallPrompt("Update downloaded! Install now?");
            } else if (state == UpdateState::Error) {
                ShowError("Download failed: " + message);
            }
        }
    );
}

// User clicks "Install Now"
void OnInstallNowClicked() {
    if (updateManager_->InstallUpdate()) {
        ShowMessage("Installing update... Please restart your DAW.");
        // Optionally: Close plugin UI window
        ClosePluginWindow();
    } else {
        ShowError("Failed to start installer: " + updateManager_->GetLastError());
    }
}
```

### Threading Model

```ASCII
Main Thread (DAW Audio Thread)
    │
    └─→ [NEVER BLOCK]

UI Thread (Plugin UI)
    │
    ├─→ UpdateManager::CheckForUpdates()
    │   └─→ Spawns background thread
    │
    ├─→ UpdateManager::DownloadUpdate()
    │   └─→ Spawns background thread
    │
    └─→ UpdateManager::InstallUpdate()
        └─→ Forks installer process (detached)

Background Thread
    │
    ├─→ HTTP requests (manifest, download)
    ├─→ Signature verification
    ├─→ File I/O
    └─→ Callbacks to UI thread (via message queue)
```

**Critical:** Never block the audio thread. All update operations run in background threads or detached processes.

---

## State Persistence

Updates might span multiple plugin sessions. Need to persist state.

### State File

**Location:** `~/.config/yourplugin/update_state.json`

```json
{
  "last_check_time": "2025-10-07T12:00:00Z",
  "pending_update": {
    "version": "1.1.0",
    "download_path": "/Users/you/.config/yourplugin/downloads/YourPlugin-1.1.0.pkg",
    "download_completed": true,
    "sha256_verified": true
  },
  "rollout_bucket": 42,
  "channel": "stable"
}
```

### State Recovery

```cpp
void UpdateManager::Initialize(...) {
    // Load persisted state
    auto state = LoadState();

    // If there's a pending update, restore it
    if (state.pendingUpdate.has_value() &&
        state.pendingUpdate->downloadCompleted) {

        // Verify downloaded file still exists and is valid
        if (std::filesystem::exists(state.pendingUpdate->downloadPath)) {
            // Restore UpdateAvailable state
            currentState_ = UpdateState::DownloadComplete;
            availableUpdate_ = state.pendingUpdate;

            // Show notification to user
            NotifyUI("Update ready to install!");
        }
    }
}
```

This ensures if user downloads an update but doesn't install immediately, it persists across DAW restarts.

---

## Error Handling

### Error Categories

```cpp
enum class UpdateError {
    // Network errors
    NetworkUnreachable,
    ManifestFetchFailed,
    DownloadFailed,

    // Verification errors
    SignatureVerificationFailed,
    HashVerificationFailed,
    ManifestParseError,

    // Installation errors
    InsufficientDiskSpace,
    InstallationFailed,
    PermissionDenied,

    // System errors
    FileSystemError,
    Unknown
};

struct Result<T> {
    bool ok() const;
    T value() const;
    UpdateError error() const;
    std::string errorMessage() const;

    static Result<T> Ok(T val);
    static Result<T> Error(UpdateError err, const std::string& msg);
};
```

### Retry Logic

```cpp
// Exponential backoff for transient errors
class RetryPolicy {
public:
    bool ShouldRetry(UpdateError error, int attemptCount) {
        if (attemptCount >= maxRetries_) return false;

        // Retry transient errors
        switch (error) {
            case UpdateError::NetworkUnreachable:
            case UpdateError::ManifestFetchFailed:
            case UpdateError::DownloadFailed:
                return true;
            default:
                return false; // Don't retry permanent errors
        }
    }

    std::chrono::milliseconds GetBackoffDuration(int attemptCount) {
        // Exponential: 1s, 2s, 4s, 8s, 16s
        return std::chrono::seconds(1 << attemptCount);
    }

private:
    int maxRetries_ = 5;
};
```

### User-Facing Error Messages

```cpp
std::string GetUserFriendlyErrorMessage(UpdateError error) {
    switch (error) {
        case UpdateError::NetworkUnreachable:
            return "Cannot connect to update server. Check your internet connection.";

        case UpdateError::SignatureVerificationFailed:
            return "Update verification failed. The update may be corrupted or tampered with.";

        case UpdateError::InsufficientDiskSpace:
            return "Not enough disk space to download update. Free up at least 100MB.";

        case UpdateError::InstallationFailed:
            return "Installation failed. Try downloading the update manually from our website.";

        default:
            return "An unexpected error occurred. Please try again later.";
    }
}
```

---

## Security Considerations

### 1. Embedded Public Key

```cpp
// In your build configuration
// PublicKey.h (generated at build time)
namespace YourPlugin {
namespace Update {

// This is the Ed25519 public key for verifying manifest signatures
// DO NOT modify this - it's generated from your private key
constexpr const char* kManifestPublicKey =
    "MCowBQYDK2VwAyEA...base64...==";

} // namespace Update
} // namespace YourPlugin
```

**Critical:** This key is embedded in the plugin binary at compile time. Never fetch it from the network.

### 2. HTTPS Only

```cpp
UpdateChecker::UpdateChecker(const std::string& manifestUrl, ...) {
    // Enforce HTTPS
    if (!manifestUrl.starts_with("https://")) {
        throw std::invalid_argument("Manifest URL must use HTTPS");
    }
    manifestUrl_ = manifestUrl;
}
```

### 3. Certificate Pinning (Optional, Advanced)

For extra security, pin the update server's TLS certificate:

```cpp
http_->SetCertificatePinning({
    // SHA-256 hash of your GCP server's certificate
    "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA="
});
```

This prevents MITM attacks even if a CA is compromised.

---

## Dependencies

### External Libraries

**libcurl** (HTTP client):

```bash
# macOS
brew install curl

# Link in CMake
target_link_libraries(YourPlugin PRIVATE CURL::libcurl)
```

**libsodium** (Ed25519 signatures):

```bash
# macOS
brew install libsodium

# Link in CMake
target_link_libraries(YourPlugin PRIVATE sodium)
```

**nlohmann/json** (JSON parsing):

```cpp
// Header-only, just include
#include <nlohmann/json.hpp>
```

These are standard, well-maintained libraries used in production software.

---

## Testing Strategy

### Unit Tests

Test each component in isolation:

```cpp
// test/UpdateChecker_test.cpp
TEST(UpdateChecker, ParsesManifestCorrectly) {
    std::string mockManifest = R"({
        "manifest": {...},
        "signature": "...",
        "signed_at": "..."
    })";

    UpdateChecker checker("https://updates.test.com", "mock-key");
    auto result = checker.VerifyAndParseManifest(mockManifest);

    ASSERT_TRUE(result.ok());
    EXPECT_EQ(result.value().version, "1.1.0");
}

TEST(UpdateChecker, RejectsInvalidSignature) {
    std::string tampered = R"({"manifest": {...}, "signature": "invalid"})";

    UpdateChecker checker("https://updates.test.com", realPublicKey);
    auto result = checker.VerifyAndParseManifest(tampered);

    ASSERT_FALSE(result.ok());
    EXPECT_EQ(result.error(), UpdateError::SignatureVerificationFailed);
}

TEST(UpdateDownloader, VerifiesHashCorrectly) {
    // Download to temp file
    // Verify correct hash passes
    // Verify incorrect hash fails
}

TEST(VersionComparison, ComparesVersionsCorrectly) {
    EXPECT_TRUE(Version::Parse("1.0.0") < Version::Parse("1.0.1"));
    EXPECT_TRUE(Version::Parse("1.9.9") < Version::Parse("2.0.0"));
}
```

### Integration Tests

Test full update flow with mock server:

```cpp
// test/UpdateManager_integration_test.cpp
TEST(UpdateManager, FullUpdateFlow) {
    // Start mock HTTP server
    MockUpdateServer server;
    server.ServeMockManifest("1.1.0");
    server.ServeMockPackage("mock-installer.pkg");

    // Run update flow
    UpdateManager manager;
    manager.Initialize("1.0.0");

    bool checkCompleted = false;
    manager.CheckForUpdates([&](UpdateState state, const std::string& msg) {
        if (state == UpdateState::UpdateAvailable) {
            checkCompleted = true;
        }
    });

    WaitFor(checkCompleted, 5s);
    ASSERT_TRUE(checkCompleted);

    // Download
    bool downloadCompleted = false;
    manager.DownloadUpdate(
        [](float, int64_t, int64_t) {},
        [&](UpdateState state, const std::string&) {
            if (state == UpdateState::DownloadComplete) {
                downloadCompleted = true;
            }
        }
    );

    WaitFor(downloadCompleted, 30s);
    ASSERT_TRUE(downloadCompleted);

    // Verify downloaded file exists
    auto update = manager.GetAvailableUpdate();
    ASSERT_TRUE(std::filesystem::exists(update->downloadPath));
}
```

### Manual Testing Checklist

- [ ] Check for updates when no update available
- [ ] Check for updates when update available
- [ ] Download update with progress tracking
- [ ] Cancel download mid-way
- [ ] Resume interrupted download
- [ ] Install update successfully
- [ ] Verify plugin version after restart
- [ ] Test rollback from backup
- [ ] Test with network disconnected
- [ ] Test with tampered manifest (should fail)
- [ ] Test with corrupted download (should fail hash check)

---

## Implementation Phases

### Phase 1: Core Components (Week 1)

- Implement UpdateChecker (manifest fetch + verify)
- Implement Version comparison
- Implement basic UpdateManager state machine
- Unit tests for all components

### Phase 2: Download & Verify (Week 2)

- Implement UpdateDownloader with resume support
- Implement SHA-256 verification
- Add progress callbacks
- Integration tests with mock server

### Phase 3: Installer Integration (Week 3)

- Implement UpdateInstaller (platform-specific)
- Test with real installers (the .pkg we designed)
- Add state persistence
- Test full flow end-to-end

### Phase 4: UI Integration (Week 4)

- Add update UI to plugin
- Wire up callbacks
- Add user preferences (auto-check, beta channel, etc.)
- Polish error messages

### Phase 5: Telemetry & Polish (Week 5)

- Implement TelemetryReporter
- Add retry logic
- Comprehensive error handling
- Beta testing with real users

---

## Summary

This client implementation design provides:

**✅ Security:** Ed25519 signature verification, SHA-256 hash checking, HTTPS only
**✅ Reliability:** Retry logic, resume support, state persistence
**✅ Performance:** Non-blocking, background threads, efficient downloads
**✅ Safety:** Backups, rollback, crash recovery
**✅ Observability:** Telemetry reporting, error tracking
**✅ User Experience:** Progress tracking, clear error messages, automatic checks

The design integrates cleanly with:

- Priority 1: Security (signature verification)
- Priority 2: Rollout logic (rollout percentage checking)
- Priority 3: Telemetry (event reporting)
- The macOS installer we just designed (runs as detached process)

---

## Next Steps

Now we're ready to:

1. **Adapt the installer scripts to iPlug2 structure** (with full context of how they'll be called)
2. **Implement the C++ update system classes**
3. **Add UI integration**
4. **Test end-to-end**
