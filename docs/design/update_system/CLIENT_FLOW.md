# Plugin Updater - Client Flow Documentation

## Overview

This document describes the complete client-side update flow for the plugin updater system. The client is responsible for checking, downloading, verifying, and installing plugin updates.

## High-Level Flow

```mermaid
flowchart TD
    Start([Application Startup]) --> Init[Initialize Update Client]
    Init --> Check[Check for Updates]
    Check --> Compare{Update Available?}

    Compare -- No --> NoAction[No Action Needed]
    Compare -- Yes --> Download[Download Update Package]

    Download --> DownloadOK{Download Success?}
    DownloadOK -- No --> ReportError[Report Download Error]
    DownloadOK -- Yes --> Verify[Verify Package Integrity]

    Verify --> VerifyOK{Verification Pass?}
    VerifyOK -- No --> ReportError
    VerifyOK -- Yes --> Install[Install Update]

    Install --> InstallOK{Install Success?}
    InstallOK -- No --> Rollback[Attempt Rollback]
    InstallOK -- Yes --> Success[Update Complete]

    Rollback --> ReportError
    NoAction --> End([End])
    Success --> End
    ReportError --> End
```

## Detailed Component Flow

### Phase 1: Initialization

**Responsibility:** Set up the update client with configuration and dependencies.

```yaml
Inputs:
  - Config file path or embedded config
  - Server URL
  - Current plugin version
  - Installation directory

Outputs:
  - Configured UpdateClient instance
  - Validated configuration

Error Conditions:
  - Invalid configuration
  - Missing required directories
  - Network unavailable
```

**Implementation Notes:**

- Load configuration (server URL, timeout values, retry policies)
- Initialize HTTP client with appropriate timeouts
- Initialize file system utilities
- Create necessary directories (download staging, backup)
- Validate write permissions

---

### Phase 2: Check for Updates

**Responsibility:** Query server for available updates and compare versions.

```yaml
Inputs:
  - Current plugin version
  - Server version endpoint URL

Outputs:
  - UpdateInfo structure:
    - available_version: string
    - download_url: string
    - sha256_hash: string
    - size_bytes: int64
    - release_notes: string (optional)
    - is_critical: bool

Error Conditions:
  - Network timeout
  - Server unreachable (HTTP 5xx)
  - Invalid response format
  - Version parse error
```

**API Contract:**

```json
GET /api/v1/plugins/{plugin_id}/version

Response (200 OK):
{
  "version": "1.2.3",
  "download_url": "https://updates.example.com/plugin_v1.2.3.pkg",
  "sha256": "abcd1234...",
  "size_bytes": 10485760,
  "release_notes": "Bug fixes and improvements",
  "is_critical": false,
  "min_client_version": "0.5.0"
}
```

**Version Comparison Logic:**

- Parse semantic versions (MAJOR.MINOR.PATCH)
- Compare: available_version > current_version
- Check compatibility: client_version >= min_client_version

**Decision Points:**

- If no update available → exit gracefully
- If update available but not critical → respect user preferences (auto-update setting)
- If critical update → proceed regardless of user preference

---

### Phase 3: Download Update Package

**Responsibility:** Download the update package to a staging area.

```yaml
Inputs:
  - download_url: string
  - expected_sha256: string
  - staging_directory: path

Outputs:
  - Downloaded file path
  - Actual file size

Error Conditions:
  - Network interruption
  - Disk full
  - Download timeout
  - Server returns 4xx/5xx
  - Partial download (content-length mismatch)
```

**Implementation Details:**

1. **Pre-flight Checks:**
   - Verify available disk space (2x package size for safety)
   - Check staging directory exists and is writable
   - Clean up any stale .part files from previous failed attempts

2. **Download Process:**
   - Generate temp filename: `{plugin_id}_v{version}.pkg.part`
   - HTTP GET with streaming to avoid memory exhaustion
   - Progress tracking (bytes downloaded / total bytes)
   - Write to temp file atomically

3. **Resume Support (Future Enhancement):**
   - Use HTTP Range headers for partial downloads
   - Store download state for resumable downloads

**Error Recovery:**

- Retry transient errors (3 attempts with exponential backoff)
- Clean up partial downloads on failure
- Log detailed error information

---

### Phase 4: Verify Package Integrity

**Responsibility:** Ensure downloaded package matches expected hash.

```yaml
Inputs:
  - downloaded_file_path: path
  - expected_sha256: string

Outputs:
  - verification_result: bool
  - actual_sha256: string

Error Conditions:
  - Hash mismatch
  - File unreadable
  - Corrupted file
```

**Implementation Details:**

1. **SHA-256 Verification:**
   - Stream file in chunks to avoid loading entire file into memory
   - Compute SHA-256 hash
   - Compare (case-insensitive) with expected hash

2. **Additional Checks (Future):**
   - Verify package signature (code signing)
   - Check package format/structure
   - Validate package metadata

**Error Handling:**

- Hash mismatch → delete downloaded file, report error
- File corruption → delete file, attempt re-download (once)
- Log both expected and actual hash for debugging

---

### Phase 5: Install Update

**Responsibility:** Atomically replace old plugin with new version.

```yaml
Inputs:
  - verified_package_path: path
  - installation_directory: path
  - backup_directory: path

Outputs:
  - installation_result: bool
  - previous_version_backup_path: path

Error Conditions:
  - Insufficient permissions
  - Installation directory locked (plugin in use)
  - Disk full during installation
  - Corrupted package contents
```

**Installation Strategy:**

### Option A: Atomic Rename (Current Implementation)

```yaml
1. Create backup of current plugin:
   - Move current → backup/{plugin_id}_v{old_version}_{timestamp}

2. Extract/move new plugin:
   - Unpack verified package to temp location
   - Validate extracted contents
   - Atomically rename temp → installation directory

3. Cleanup:
   - Remove old backup (keep last N backups)
   - Delete verified package from staging
```

### Option B: Two-Phase Commit (Future Enhancement)

```yaml
Phase 1 - Prepare:
  - Extract to temp directory
  - Validate all files
  - Mark as "pending installation"

Phase 2 - Commit:
  - Backup current version
  - Atomically swap directories
  - Mark as "installed"

Abort:
  - Clean up temp directory
  - Restore from backup if necessary
```

**Critical Sections:**

- File operations must be atomic to prevent corrupt state
- Use file system rename() for atomicity where possible
- Fsync directories to ensure durability

**Rollback Strategy:**

- Keep backup of previous version
- On install failure, restore from backup
- Validate restored version before reporting success

---

### Phase 6: Post-Installation

**Responsibility:** Verify installation and clean up.

```yaml
Tasks:
  1. Verify new plugin loads correctly (smoke test)
  2. Update version tracking file
  3. Clean up staging area
  4. Remove old backups (retention policy)
  5. Report success to server (telemetry)

Error Conditions:
  - New plugin fails to load → rollback
  - Version file update fails → warning only
```

**Verification Tests:**

- Basic load test (can the plugin be loaded?)
- Version query (does it report correct version?)
- API compatibility check (does it implement required interfaces?)

---

## State Management

The client maintains state across the update process:

```cpp
enum class UpdateState {
    IDLE,              // No update in progress
    CHECKING,          // Querying server for updates
    DOWNLOADING,       // Download in progress
    VERIFYING,         // Hash verification
    INSTALLING,        // Installation in progress
    ROLLING_BACK,      // Reverting to previous version
    COMPLETE,          // Update successful
    FAILED             // Update failed (see error details)
};

struct UpdateProgress {
    UpdateState state;
    double progress_percent;      // 0.0 - 100.0
    std::string current_phase;    // Human-readable description
    std::optional<std::string> error_message;
    std::chrono::system_clock::time_point started_at;
};
```

**State Transitions:**

```ASCII
IDLE → CHECKING → DOWNLOADING → VERIFYING → INSTALLING → COMPLETE
                      ↓             ↓            ↓
                   FAILED ← FAILED ← FAILED ← ROLLING_BACK
                                                   ↓
                                                FAILED
```

---

## Error Handling Strategy

### Error Categories

1. **Transient Errors** (Retry):
   - Network timeouts
   - Server temporarily unavailable (503)
   - Disk temporarily full

2. **Permanent Errors** (Fail):
   - Hash mismatch
   - Server returns 404
   - Invalid package format
   - Insufficient permissions

3. **Critical Errors** (Rollback):
   - Installation fails
   - New plugin doesn't load
   - Corrupt installation state

### Retry Policy

```cpp
struct RetryPolicy {
    int max_attempts = 3;
    std::chrono::milliseconds initial_backoff{1000};
    double backoff_multiplier = 2.0;
    std::chrono::milliseconds max_backoff{30000};
};
```

**Exponential Backoff:**

- Attempt 1: immediate
- Attempt 2: 1s delay
- Attempt 3: 2s delay
- Attempt 4: 4s delay (capped at max_backoff)

---

## Configuration

```json
{
  "update_client": {
    "server_url": "https://updates.example.com",
    "check_interval_seconds": 3600,
    "auto_update_enabled": true,
    "auto_update_critical_only": false,
    "download_timeout_ms": 300000,
    "connect_timeout_ms": 5000,
    "staging_directory": "/var/tmp/plugin_updates",
    "backup_directory": "/var/backups/plugins",
    "max_backups_retained": 3,
    "retry_policy": {
      "max_attempts": 3,
      "initial_backoff_ms": 1000,
      "backoff_multiplier": 2.0,
      "max_backoff_ms": 30000
    }
  }
}
```

---

## Security Considerations

1. **HTTPS Only:** All network communication must use HTTPS
2. **Certificate Validation:** Verify server certificates
3. **Hash Verification:** SHA-256 minimum, consider SHA-512
4. **Code Signing:** Verify digital signatures on packages (future)
5. **Permissions:** Run with minimum required privileges
6. **Sandboxing:** Consider sandboxed installation process

---

## Performance Considerations

1. **Streaming:** Download and hash in streaming fashion (avoid loading entire file)
2. **Concurrent Operations:** Where safe (e.g., checking multiple plugins)
3. **Background Updates:** Don't block main application
4. **Rate Limiting:** Respect server rate limits
5. **Bandwidth:** Consider bandwidth throttling for large updates

---

## Logging and Telemetry

**Log Levels:**

- ERROR: Update failures, critical issues
- WARN: Retries, non-critical issues
- INFO: Phase transitions, successful updates
- DEBUG: Detailed operation traces

**Telemetry Events:**

- Update check performed
- Update available
- Download started/completed
- Verification passed/failed
- Installation success/failure
- Rollback performed

---

## Testing Strategy

### Unit Tests

- Version comparison logic
- Hash verification
- Retry policy behavior
- State transitions

### Integration Tests

- Full update flow with mock server
- Network error simulation
- Disk full simulation
- Concurrent update attempts

### End-to-End Tests

- Real server communication
- Actual package download/install
- Rollback scenarios
- Performance benchmarks

---

## Future Enhancements

1. **Delta Updates:** Only download changed portions
2. **Peer-to-Peer Distribution:** Reduce server load
3. **Update Scheduling:** Install at convenient times
4. **Bandwidth Management:** Throttle downloads
5. **Update Channels:** Stable, beta, dev tracks
6. **Dependency Management:** Handle plugin dependencies
7. **Progressive Rollout:** Gradual rollout to users
8. **A/B Testing:** Test updates with subset of users

---

## API Specifications

### Version Check API

**Request:**

```text
GET /api/v1/plugins/{plugin_id}/version
Headers:
  User-Agent: PluginUpdater/1.0
  X-Client-Version: 0.1.0
  X-Current-Plugin-Version: 1.0.0
```

**Response:**

```json
{
  "version": "1.2.3",
  "download_url": "https://cdn.example.com/plugins/myplugin-v1.2.3.pkg",
  "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "size_bytes": 10485760,
  "release_notes": "## Changes\n- Fixed bug #123\n- Added feature X",
  "is_critical": false,
  "min_client_version": "0.5.0",
  "released_at": "2025-10-01T12:00:00Z"
}
```

### Update Report API (Future)

**Request:**

```text
POST /api/v1/plugins/{plugin_id}/install_report
{
  "client_id": "unique-client-id",
  "previous_version": "1.0.0",
  "new_version": "1.2.3",
  "success": true,
  "duration_ms": 45000,
  "error": null
}
```

---

## Implementation Checklist

### Phase 1 (Current)

- [x] HTTP client with timeout support
- [x] Atomic file operations
- [x] Download with hash verification
- [ ] Version checking logic
- [ ] Configuration management
- [ ] State machine implementation

### Phase 2 (Next)

- [ ] Installation logic
- [ ] Backup/rollback mechanism
- [ ] Error handling and retry logic
- [ ] Progress tracking
- [ ] Logging infrastructure

### Phase 3 (Future)

- [ ] Code signing verification
- [ ] Delta updates
- [ ] Update scheduling
- [ ] Telemetry reporting
- [ ] Multiple update channels

---

## Open Questions

1. **Package Format:** What format for plugin packages? (ZIP, tar.gz, custom?)
2. **Plugin Loading:** How does the host application load plugins? (shared library, executable, script?)
3. **Update Frequency:** How often should we check for updates?
4. **User Interaction:** Should updates require user confirmation?
5. **Multiple Plugins:** How do we handle updates for multiple plugins?
6. **Dependencies:** How do we handle plugin dependencies?
7. **Rollback Window:** How long should we keep old versions?

---

## Document Revision History

- 2025-10-01: Initial version (Phase 1 planning)
