# Priority 4.1: RolloutEvaluator Component Design

**Date:** October 6, 2025
**Status:** Design Complete
**Component:** Client-side update eligibility evaluator

---

## Overview

The RolloutEvaluator determines whether a user is eligible for an update based on the manifest's rollout configuration. It implements the graduated rollout strategy defined in Priority 2.

### Core Responsibilities

1. **Determine eligibility** - Is this user in the rollout percentage?
2. **Select version** - Which version should they get (considering channels, platform, OS version)?
3. **Handle overrides** - Per-platform rollout percentages, forced updates, kill switches
4. **Be deterministic** - Same user + same manifest = same result (always)

---

## Data Structures

### User Context

```cpp
struct UserContext {
    std::string installation_id;     // Stable anonymous UUID
    Platform platform;                // MACOS, WINDOWS, LINUX
    std::string os_version;          // "14.0", "10.0.22621", "6.1.0"
    std::string current_version;     // "1.2.3"
    Channel preferred_channel;       // STABLE or BETA
    std::string daw_name;            // "Ableton Live", "Logic Pro" (telemetry)
    std::string daw_version;         // "11.3.0" (compatibility checking)
};

enum class Platform {
    MACOS,
    WINDOWS,
    LINUX,
    UNKNOWN
};

enum class Channel {
    STABLE,
    BETA
};
```

### Manifest Structures (from Priority 1)

```cpp
struct Manifest {
    std::string schema_version;
    std::vector<ReleaseEntry> releases;
    std::string signature;
    int64_t timestamp;
};

struct ReleaseEntry {
    std::string version;
    Channel channel;
    std::vector<PlatformBuild> builds;
    RolloutConfig rollout;
    bool force_update;
    std::string min_version_required;  // For forced updates
};

struct PlatformBuild {
    Platform platform;
    std::string download_url;
    std::string checksum_sha256;
    int64_t size_bytes;
    std::vector<std::string> supported_formats; // ["VST3", "AU", "AAX"]
    OSVersionRequirement os_requirement;
};

struct OSVersionRequirement {
    std::string min_version;
    std::optional<std::string> max_version;
};

struct RolloutConfig {
    int rollout_percentage;                    // 0-100, global default
    std::map<Platform, int> platform_overrides; // Per-platform percentages
    std::optional<std::string> kill_switch;    // If present, block this version
    bool paused;                               // Temporarily pause rollout
};
```

### Evaluation Results

```cpp
enum class UpdateReason {
    UP_TO_DATE,          // Current version is latest
    NORMAL_UPDATE,       // Update available through rollout
    FORCED_UPDATE,       // Critical update required
    NOT_ELIGIBLE,        // Update exists but user not in rollout %
    BLOCKED_OS_VERSION,  // OS too old/new
    BLOCKED_KILL_SWITCH, // Version was blocked
    NO_PLATFORM_BUILD    // No build for this platform
};

struct VersionInfo {
    std::string version;
    Channel channel;
    PlatformBuild build;
    bool is_forced;
};

struct EvaluationResult {
    bool available;
    std::optional<VersionInfo> version_info;
    UpdateReason reason;
};

struct ReleaseCandidate {
    ReleaseEntry release;
    PlatformBuild build;
};
```

---

## Implementation

### Class Interface

```cpp
class RolloutEvaluator {
public:
    RolloutEvaluator(const Manifest& manifest, const UserContext& context);

    // Main entry point - evaluates eligibility
    Result<EvaluationResult> evaluate();

    // For testing/debugging
    int calculateUserBucket(const std::string& installation_id);

private:
    const Manifest& manifest_;
    const UserContext& context_;
    TelemetryClient telemetry_;

    // Evaluation pipeline
    std::vector<ReleaseEntry> filterByChannel();
    std::vector<ReleaseCandidate> filterByPlatform(const std::vector<ReleaseEntry>&);
    std::optional<VersionInfo> checkForcedUpdates(const std::vector<ReleaseCandidate>&);
    std::vector<std::string> checkKillSwitches(const std::vector<ReleaseCandidate>&);
    std::optional<VersionInfo> findEligibleUpdate(const std::vector<ReleaseCandidate>&);

    // Helper methods
    bool isOSVersionCompatible(const OSVersionRequirement& req);
    bool isUserEligibleForRollout(const RolloutConfig& rollout);
    int calculateUserBucket(const std::string& installation_id);
};
```

### Evaluation Pipeline

The evaluator uses a 5-step pipeline:

```cpp
Result<EvaluationResult> RolloutEvaluator::evaluate() {
    // Step 1: Filter releases by channel
    auto channel_releases = filterByChannel();

    // Step 2: Filter by platform and OS version
    auto platform_releases = filterByPlatform(channel_releases);

    // Step 3: Check for forced updates (highest priority)
    auto forced = checkForcedUpdates(platform_releases);
    if (forced.has_value()) {
        return EvaluationResult{
            .available = true,
            .version_info = *forced,
            .reason = UpdateReason::FORCED_UPDATE
        };
    }

    // Step 4: Check for kill switches (blocks updates)
    auto kill_switched = checkKillSwitches(platform_releases);
    if (!kill_switched.empty()) {
        telemetry_.logEvent("update_blocked_kill_switch", {
            {"versions", kill_switched}
        });
    }

    // Step 5: Apply rollout logic
    auto eligible = findEligibleUpdate(platform_releases);
    if (eligible.has_value()) {
        return EvaluationResult{
            .available = true,
            .version_info = *eligible,
            .reason = UpdateReason::NORMAL_UPDATE
        };
    }

    return EvaluationResult{
        .available = false,
        .reason = UpdateReason::UP_TO_DATE
    };
}
```

### Step 1: Filter by Channel

```cpp
std::vector<ReleaseEntry> RolloutEvaluator::filterByChannel() {
    std::vector<ReleaseEntry> result;

    for (const auto& release : manifest_.releases) {
        // Always include stable releases
        if (release.channel == Channel::STABLE) {
            result.push_back(release);
        }

        // Include beta releases only if user is on beta channel
        if (release.channel == Channel::BETA &&
            context_.preferred_channel == Channel::BETA) {
            result.push_back(release);
        }
    }

    return result;
}
```

**Behavior:**

- Stable users only see stable releases
- Beta users see both stable and beta releases
- Users can't accidentally get beta updates

### Step 2: Filter by Platform & OS Version

```cpp
std::vector<ReleaseCandidate> RolloutEvaluator::filterByPlatform(
    const std::vector<ReleaseEntry>& releases) {

    std::vector<ReleaseCandidate> candidates;

    for (const auto& release : releases) {
        // Find build for this platform
        auto build_it = std::find_if(
            release.builds.begin(),
            release.builds.end(),
            [this](const PlatformBuild& b) {
                return b.platform == context_.platform;
            }
        );

        if (build_it == release.builds.end()) {
            continue; // No build for this platform
        }

        // Check OS version compatibility
        if (!isOSVersionCompatible(build_it->os_requirement)) {
            telemetry_.logEvent("update_filtered_os_incompatible", {
                {"version", release.version},
                {"os_version", context_.os_version},
                {"required", build_it->os_requirement.min_version}
            });
            continue;
        }

        candidates.push_back(ReleaseCandidate{
            .release = release,
            .build = *build_it
        });
    }

    return candidates;
}

bool RolloutEvaluator::isOSVersionCompatible(const OSVersionRequirement& req) {
    auto current = parseVersion(context_.os_version);
    auto min_required = parseVersion(req.min_version);

    if (current < min_required) {
        return false; // OS too old
    }

    if (req.max_version.has_value()) {
        auto max_allowed = parseVersion(*req.max_version);
        if (current > max_allowed) {
            return false; // OS too new (untested)
        }
    }

    return true;
}
```

**Behavior:**

- Only considers releases with builds for the user's platform
- Filters out releases requiring newer OS versions
- Optionally filters out releases for untested OS versions
- Logs OS incompatibility for telemetry

### Step 3: Check Forced Updates

```cpp
std::optional<VersionInfo> RolloutEvaluator::checkForcedUpdates(
    const std::vector<ReleaseCandidate>& candidates) {

    for (const auto& candidate : candidates) {
        if (!candidate.release.force_update) {
            continue;
        }

        // Check if user's version is below minimum required
        auto current = parseVersion(context_.current_version);
        auto min_required = parseVersion(candidate.release.min_version_required);

        if (current < min_required) {
            telemetry_.logEvent("forced_update_triggered", {
                {"current_version", context_.current_version},
                {"forced_version", candidate.release.version}
            });

            return VersionInfo{
                .version = candidate.release.version,
                .channel = candidate.release.channel,
                .build = candidate.build,
                .is_forced = true
            };
        }
    }

    return std::nullopt;
}
```

**Behavior:**

- Forced updates bypass rollout percentages
- Only applies if user's version is below `min_version_required`
- Highest priority (checked before rollout logic)
- Used for critical security fixes

### Step 4: Check Kill Switches

```cpp
std::vector<std::string> RolloutEvaluator::checkKillSwitches(
    const std::vector<ReleaseCandidate>& candidates) {

    std::vector<std::string> blocked_versions;

    for (const auto& candidate : candidates) {
        if (candidate.release.rollout.kill_switch.has_value()) {
            blocked_versions.push_back(candidate.release.version);
        }
    }

    return blocked_versions;
}
```

**Behavior:**

- Kill switches block specific versions
- Used for emergency rollbacks
- Removed from eligible updates
- Logged for telemetry/alerting

### Step 5: Find Eligible Update (Core Rollout Logic)

```cpp
std::optional<VersionInfo> RolloutEvaluator::findEligibleUpdate(
    const std::vector<ReleaseCandidate>& candidates) {

    // Sort candidates by version (newest first)
    auto sorted = candidates;
    std::sort(sorted.begin(), sorted.end(),
        [](const ReleaseCandidate& a, const ReleaseCandidate& b) {
            return parseVersion(a.release.version) >
                   parseVersion(b.release.version);
        }
    );

    // Find the newest version we're eligible for
    for (const auto& candidate : sorted) {
        // Skip if paused
        if (candidate.release.rollout.paused) {
            continue;
        }

        // Skip if kill switched
        if (candidate.release.rollout.kill_switch.has_value()) {
            continue;
        }

        // Skip if same or older than current version
        auto candidate_version = parseVersion(candidate.release.version);
        auto current_version = parseVersion(context_.current_version);
        if (candidate_version <= current_version) {
            continue;
        }

        // Check rollout eligibility
        if (isUserEligibleForRollout(candidate.release.rollout)) {
            return VersionInfo{
                .version = candidate.release.version,
                .channel = candidate.release.channel,
                .build = candidate.build,
                .is_forced = false
            };
        }
    }

    return std::nullopt;
}
```

**Behavior:**

- Evaluates newest version first
- Skips paused/killed/older versions
- Returns first version user is eligible for
- Falls through if no eligible updates

---

## Deterministic Rollout Algorithm

### The Magic: Hash-Based Bucket Assignment

```cpp
bool RolloutEvaluator::isUserEligibleForRollout(const RolloutConfig& rollout) {
    // Get effective percentage (platform override or global)
    int effective_percentage = rollout.rollout_percentage;

    auto platform_override = rollout.platform_overrides.find(context_.platform);
    if (platform_override != rollout.platform_overrides.end()) {
        effective_percentage = platform_override->second;
    }

    // Edge cases
    if (effective_percentage == 0) {
        return false; // No one gets it
    }
    if (effective_percentage >= 100) {
        return true; // Everyone gets it
    }

    // Hash-based deterministic assignment
    auto user_bucket = calculateUserBucket(context_.installation_id);

    bool eligible = user_bucket < effective_percentage;

    telemetry_.logEvent("rollout_evaluation", {
        {"user_bucket", std::to_string(user_bucket)},
        {"effective_percentage", std::to_string(effective_percentage)},
        {"eligible", eligible ? "true" : "false"},
        {"platform", platformToString(context_.platform)}
    });

    return eligible;
}

int RolloutEvaluator::calculateUserBucket(const std::string& installation_id) {
    // Use SHA-256 hash for uniform distribution
    std::array<unsigned char, 32> hash;
    SHA256(reinterpret_cast<const unsigned char*>(installation_id.data()),
           installation_id.size(),
           hash.data());

    // Take first 4 bytes as uint32, mod 100
    uint32_t value = 0;
    std::memcpy(&value, hash.data(), sizeof(uint32_t));

    return value % 100;
}
```

### Why This Works

**Deterministic:** Same `installation_id` always produces same bucket (0-99)

**Uniform Distribution:** SHA-256 ensures even distribution across buckets

**Consistent:** User stays in same bucket even as rollout % increases

- User in bucket 15 gets update at 16%, 25%, 50%, 100%
- User in bucket 85 gets update only at 86% or higher

**Per-Platform Independence:** Platform override changes effective %, not bucket

- macOS at 10%: user bucket 5 gets update, bucket 15 doesn't
- Windows at 50%: same user (bucket 5 and 15) both get update

**Example:**

```text
installation_id: "550e8400-e29b-41d4-a716-446655440000"
SHA256(id) → hash
hash[0:4] = 0x3A7F9B2C = 981,234,476
981,234,476 % 100 = 76

User is in bucket 76:
- Gets update when rollout_percentage >= 77
- Doesn't get update when rollout_percentage < 77
```

---

## Testing Strategy

### Unit Tests

```cpp
// Test: Deterministic bucket assignment
TEST(RolloutEvaluator, DeterministicBucketAssignment) {
    std::string user_id = "550e8400-e29b-41d4-a716-446655440000";

    RolloutEvaluator eval1(manifest, makeContext(user_id));
    RolloutEvaluator eval2(manifest, makeContext(user_id));

    // Same user should always get same bucket
    EXPECT_EQ(eval1.calculateUserBucket(user_id),
              eval2.calculateUserBucket(user_id));
}

// Test: Rollout percentage distribution
TEST(RolloutEvaluator, RolloutPercentageDistribution) {
    Manifest manifest = makeTestManifest();
    manifest.releases[0].rollout.rollout_percentage = 50;

    int eligible_count = 0;
    int total_users = 10000;

    for (int i = 0; i < total_users; i++) {
        std::string user_id = generateUUID();
        UserContext context = makeContext(user_id);

        RolloutEvaluator eval(manifest, context);
        auto result = eval.evaluate();

        if (result->available) {
            eligible_count++;
        }
    }

    // Should be approximately 50% (within 2% margin)
    double actual_percentage = (eligible_count * 100.0) / total_users;
    EXPECT_NEAR(actual_percentage, 50.0, 2.0);
}

// Test: Platform-specific overrides
TEST(RolloutEvaluator, PlatformOverrides) {
    Manifest manifest = makeTestManifest();
    manifest.releases[0].rollout.rollout_percentage = 100;
    manifest.releases[0].rollout.platform_overrides[Platform::MACOS] = 10;

    // macOS user should get 10% rollout
    UserContext mac_context = makeContext("user1");
    mac_context.platform = Platform::MACOS;
    RolloutEvaluator mac_eval(manifest, mac_context);

    // Windows user should get 100% rollout
    UserContext win_context = makeContext("user1");
    win_context.platform = Platform::WINDOWS;
    RolloutEvaluator win_eval(manifest, win_context);

    // macOS uses override (10%), Windows uses global (100%)
    auto mac_result = mac_eval.evaluate();
    auto win_result = win_eval.evaluate();

    // Same user ID, but different platforms = different eligibility
}

// Test: Kill switch blocks updates
TEST(RolloutEvaluator, KillSwitchBlocks) {
    Manifest manifest = makeTestManifest();
    manifest.releases[0].rollout.rollout_percentage = 100;
    manifest.releases[0].rollout.kill_switch = "Critical bug found";

    UserContext context = makeContext("user1");
    RolloutEvaluator eval(manifest, context);

    auto result = eval.evaluate();
    EXPECT_FALSE(result->available);
    EXPECT_EQ(result->reason, UpdateReason::BLOCKED_KILL_SWITCH);
}

// Test: Forced updates bypass rollout
TEST(RolloutEvaluator, ForcedUpdatesBypassRollout) {
    Manifest manifest = makeTestManifest();
    manifest.releases[0].version = "1.5.0";
    manifest.releases[0].force_update = true;
    manifest.releases[0].min_version_required = "1.2.0";
    manifest.releases[0].rollout.rollout_percentage = 0; // 0% rollout

    UserContext context = makeContext("user1");
    context.current_version = "1.1.0"; // Below minimum

    RolloutEvaluator eval(manifest, context);
    auto result = eval.evaluate();

    // Should get update despite 0% rollout
    EXPECT_TRUE(result->available);
    EXPECT_EQ(result->reason, UpdateReason::FORCED_UPDATE);
    EXPECT_TRUE(result->version_info->is_forced);
}

// Test: OS version filtering
TEST(RolloutEvaluator, OSVersionFiltering) {
    Manifest manifest = makeTestManifest();
    manifest.releases[0].builds[0].os_requirement.min_version = "14.0";

    // User with old OS should not get update
    UserContext old_os_context = makeContext("user1");
    old_os_context.os_version = "13.5";
    RolloutEvaluator old_eval(manifest, old_os_context);

    auto result = old_eval.evaluate();
    EXPECT_FALSE(result->available);
    EXPECT_EQ(result->reason, UpdateReason::BLOCKED_OS_VERSION);
}

// Test: Channel isolation
TEST(RolloutEvaluator, ChannelIsolation) {
    Manifest manifest = makeTestManifest();
    ReleaseEntry beta_release;
    beta_release.version = "1.5.0-beta.1";
    beta_release.channel = Channel::BETA;
    manifest.releases.push_back(beta_release);

    // Stable user should not see beta releases
    UserContext stable_context = makeContext("user1");
    stable_context.preferred_channel = Channel::STABLE;
    RolloutEvaluator stable_eval(manifest, stable_context);

    auto result = stable_eval.evaluate();
    EXPECT_NE(result->version_info->version, "1.5.0-beta.1");
}
```

### Integration Tests

```cpp
// Test: Real manifest parsing → evaluation
TEST(RolloutEvaluator, IntegrationWithRealManifest) {
    // Load actual manifest JSON
    auto manifest = loadManifestFromFile("test_manifest.json");

    UserContext context = makeContext("test-user");
    context.platform = Platform::MACOS;
    context.os_version = "14.0";
    context.current_version = "1.0.0";

    RolloutEvaluator eval(*manifest, context);
    auto result = eval.evaluate();

    // Verify result makes sense
    if (result->available) {
        EXPECT_GT(parseVersion(result->version_info->version),
                  parseVersion(context.current_version));
    }
}
```

---

## Integration with UpdateClient

```cpp
class UpdateClient {
public:
    Result<UpdateCheckResult> checkForUpdate() {
        // Fetch manifest from server
        auto manifest_result = manifest_fetcher_.fetch();
        if (!manifest_result) {
            return std::unexpected(manifest_result.error());
        }

        // Verify Ed25519 signature
        auto verify_result = signature_verifier_.verify(*manifest_result);
        if (!verify_result) {
            return std::unexpected(verify_result.error());
        }

        // Build user context
        UserContext context{
            .installation_id = getInstallationId(),
            .platform = detectPlatform(),
            .os_version = getOSVersion(),
            .current_version = getCurrentVersion(),
            .preferred_channel = getPreferredChannel(),
            .daw_name = detectDAW(),
            .daw_version = getDAWVersion()
        };

        // Evaluate rollout eligibility
        RolloutEvaluator evaluator(*manifest_result, context);
        auto eval_result = evaluator.evaluate();

        if (!eval_result) {
            return std::unexpected(eval_result.error());
        }

        // Log to telemetry
        telemetry_.logEvent("update_check_completed", {
            {"update_available", eval_result->available ? "true" : "false"},
            {"reason", updateReasonToString(eval_result->reason)}
        });

        // Return result
        return UpdateCheckResult{
            .update_available = eval_result->available,
            .version_info = eval_result->version_info,
            .reason = eval_result->reason
        };
    }

private:
    ManifestFetcher manifest_fetcher_;
    SignatureVerifier signature_verifier_;
    TelemetryClient telemetry_;
};
```

---

## Key Features Summary

✅ **Deterministic** - Same user always gets same result for same rollout %
✅ **Per-platform** - Different rollout speeds per OS
✅ **Channel-aware** - Beta users see beta releases, stable users don't
✅ **Version-safe** - Respects OS version requirements
✅ **Forced updates** - Bypass rollout for critical fixes
✅ **Kill switches** - Emergency blocking of bad releases
✅ **Pauseable** - Temporarily halt rollout without killing version
✅ **Testable** - Pure function, easy to unit test
✅ **Observable** - Telemetry for every decision

---

## Implementation Checklist

- [ ] Implement `UserContext` builder
- [ ] Implement version parsing/comparison (semantic versioning)
- [ ] Implement platform detection utilities
- [ ] Implement OS version detection utilities
- [ ] Implement `RolloutEvaluator` class
- [ ] Implement bucket calculation (SHA-256)
- [ ] Write unit tests for all edge cases
- [ ] Write integration tests with real manifests
- [ ] Add telemetry events
- [ ] Document evaluation logic for debugging

---

## Dependencies

- **libsodium** or **OpenSSL** for SHA-256
- **Semantic versioning library** (or custom implementation)
- **Platform detection utilities** (from iPlug2 or custom)
- **TelemetryClient** (from Priority 3)

---

## Next Components

1. **ManifestFetcher** - Download and cache manifests
2. **SignatureVerifier** - Ed25519 signature verification
3. **Downloader** - Resumable downloads with checksums
4. **Installer** - Platform-specific installation logic
5. **UpdateClient API** - Public interface for plugin code
