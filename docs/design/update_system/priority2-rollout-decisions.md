# Priority 2: Update Logic & Rollout Strategy - Decision Document

## Rollout Strategy

### 1. Graduated Rollout Tiers

**Progression**: 1% → 5% → 10% → 25% → 50% → 100%

**Per-Tier Requirements**:

- Minimum 10 successful installs before progression
- Success rate ≥ 98%
- Crash rate ≤ 1%
- Wait 1-4 hours between tiers (automated based on metrics)

### 2. Platform Independence

Each platform (macOS, Windows, Linux) rolls out **independently**:

- Different progression rates based on platform-specific metrics
- Platform-specific pause/rollback without affecting others
- Accounts for platform-specific issues (e.g., macOS 14 compatibility)

**Example**: Version 1.2.0 rollout status

- macOS: 25% (paused due to crash spike)
- Windows: 100% (completed successfully)
- Linux: 50% (progressing normally)

### 3. Channel Architecture

**Stable Channel**:

- Production-ready releases
- Conservative rollout (full tier progression)
- Most users on this channel
- Signed with production key

**Beta Channel**:

- Early access features
- Faster rollout (skip 1% tier, start at 5%)
- Opt-in users only
- More frequent updates
- Signed with development key

**Channel Switching**:

- Users can switch channels via plugin preferences
- Switching triggers immediate update check
- Beta → Stable: Safe (always moving to more stable)
- Stable → Beta: Show warning about instability

### 4. Rollout Control Mechanisms

**Automatic Progression**:

- Metrics-driven (from telemetry)
- Hourly evaluation by rollout controller
- Increases percentage when thresholds met

**Automatic Pause**:

- Success rate drops below 98%
- Crash rate exceeds 1%
- Stops progression, maintains current percentage

**Automatic Rollback**:

- Critical: Crash rate exceeds 5%
- Returns to previous stable version
- Sends alert to developer

**Manual Override**:

- Developer can pause/resume via API
- Emergency rollback button
- Force-complete rollout (skip to 100%)

### 5. User Assignment to Rollout Cohorts

**Deterministic Assignment**:

```cpp
cohort = hash(installation_id + version + platform) % 100
if cohort < rolloutPercentage:
    offer_update()
```

**Benefits**:

- Same user always in same cohort for a version
- Prevents "flapping" (update offered then withdrawn)
- Reproducible for debugging

**Installation ID**:

- Generated once on first install
- Stored in plugin preferences
- Not transmitted (used only locally for cohort assignment)

### 6. Update Check Behavior

**Frequency**:

- Check on plugin load (once per DAW session)
- Background check every 24 hours if DAW kept open
- Manual check button in preferences

**Smart Scheduling**:

- Random jitter: ±2 hours to prevent thundering herd
- Skip check if last check < 6 hours ago
- Exponential backoff on network errors

**Update Prompt**:

- Non-blocking notification in plugin UI
- "Update available: v1.2.0 → v1.3.0"
- Options: "Install Now", "Install on Quit", "Remind Later", "Skip Version"

### 7. Installation Timing

**Install on Quit** (recommended):

- Queue update for next plugin unload
- Install when DAW closes
- Safest approach (no active audio processing)

**Install Now** (advanced):

- Show warning: "DAW must restart"
- User acknowledges
- Plugin triggers DAW to unload it
- Install proceeds

**Background Install** (future):

- Download in background
- Install on next plugin load
- Requires careful version coexistence handling

### 8. Manifest Polling Strategy

**Storage Location**:

- Primary: `https://updates.yourplugin.com/manifest.json`
- Fallback: `https://storage.googleapis.com/your-bucket/manifest.json`

**Caching**:

- Cache manifest locally for 1 hour
- Use `If-Modified-Since` HTTP header
- CDN cache: 5 minutes

**Failure Handling**:

- Try primary, fall back to secondary
- Exponential backoff: 1min, 5min, 15min, 1hr, 24hr
- Don't block plugin load if update check fails

### 9. Rollback Strategy

**Automatic Rollback Triggers**:

- Crash rate > 5% at any tier
- Critical bug report from telemetry

**Rollback Process**:

1. Manifest updated to point to previous version
2. Current "bad" version users offered downgrade
3. New users get previous version
4. Alert sent to developer

**Version History**:

- Keep last 3 stable versions available
- Stored in `versions/` directory on CDN
- Manifest tracks `previousStableVersion` per platform

### 10. Edge Case Handling

**Skipped Versions**:

- User on v1.0.0, latest is v1.3.0
- Check manifest for any required intermediate updates
- Install latest directly (cumulative updates)

**Concurrent Sessions**:

- Multiple DAW instances with same plugin
- First instance to quit triggers install
- Others detect and skip (file lock)

**Corrupted Installs**:

- Detect via missing files or version mismatch
- Offer "Repair" option (re-download current version)
- Telemetry records repair events

**Network Interruptions**:

- Resume partial downloads (HTTP Range header)
- Verify partial download SHA-256 chunk-by-chunk
- Max 3 retry attempts before giving up

## Manifest Schema (Complete)

```json
{
  "version": 3,
  "generated_at": "2025-10-06T12:00:00Z",
  "channels": {
    "stable": {
      "latest_version": "1.2.0",
      "previous_stable_version": "1.1.5",
      "platforms": {
        "macos": {
          "version": "1.2.0",
          "rolloutPercentage": 25,
          "rolloutStatus": "ROLLING_OUT",
          "downloadUrl": "https://updates.yourplugin.com/v1.2.0/macos/Plugin.vst3.zip",
          "sha256": "abc123...",
          "size": 15728640,
          "releaseNotes": "https://yourplugin.com/releases/1.2.0",
          "minimumOSVersion": "10.13",
          "requiredDAWVersion": null
        },
        "windows": {
          "version": "1.2.0",
          "rolloutPercentage": 100,
          "rolloutStatus": "COMPLETED",
          "downloadUrl": "https://updates.yourplugin.com/v1.2.0/windows/Plugin.vst3.zip",
          "sha256": "def456...",
          "size": 18874368,
          "releaseNotes": "https://yourplugin.com/releases/1.2.0",
          "minimumOSVersion": "10.0.17763",
          "requiredDAWVersion": null
        },
        "linux": {
          "version": "1.2.0",
          "rolloutPercentage": 50,
          "rolloutStatus": "ROLLING_OUT",
          "downloadUrl": "https://updates.yourplugin.com/v1.2.0/linux/Plugin.vst3.tar.gz",
          "sha256": "ghi789...",
          "size": 14680064,
          "releaseNotes": "https://yourplugin.com/releases/1.2.0",
          "minimumOSVersion": null,
          "requiredDAWVersion": null
        }
      }
    },
    "beta": {
      "latest_version": "1.3.0-beta.2",
      "previous_stable_version": "1.2.0",
      "platforms": { ... }
    }
  }
}
```

## Implementation Checklist

### Step 1: Core Rollout Logic

- [ ] Implement manifest schema
- [ ] Create cohort assignment algorithm
- [ ] Build manifest parser and validator
- [ ] Test with mock data

### Step 2: Rollout Controller

- [ ] Design controller service architecture
- [ ] Integrate with BigQuery for metrics
- [ ] Implement decision tree logic
- [ ] Deploy to Cloud Run

### Step 3: Manifest Management

- [ ] Build manifest update API
- [ ] Implement atomic manifest publishing
- [ ] Add version history tracking
- [ ] Test rollback scenarios

### Step 4: Integration & Testing

- [ ] End-to-end rollout simulation
- [ ] Test automatic pause/rollback
- [ ] Load test manifest CDN
- [ ] Document manual override procedures

## Testing Strategy

**Unit Tests**:

- Cohort assignment determinism
- Manifest parsing and validation
- Decision tree logic with edge cases

**Integration Tests**:

- Graduated rollout progression
- Platform independence
- Automatic pause on metrics
- Rollback flow

**Load Tests**:

- 10,000 concurrent manifest requests
- Thundering herd (all clients check at once)
- CDN cache behavior

## Cost Estimates (10,000 active users)

- Cloud Run (rollout controller): $0 (free tier)
- Cloud Scheduler: $0 (free tier)
- Cloud Storage: $2/month
- Cloud CDN: $20/month (250GB bandwidth)

**Total**: ~$22/month

## Next Steps

- Integrate with Priority 3 (Telemetry) for metrics
- Build client-side update checker (Priority 4)
- Implement installer (Priority 4)
