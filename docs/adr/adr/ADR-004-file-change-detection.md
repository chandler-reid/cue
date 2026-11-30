# ADR-004: File Change Detection Method

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team
**Related:** [Architecture Document v1.1](../architecture/note-plugin-arch-v1.md)

## Context

The plugin needs to detect when the DAW project file changes so it can:

- Re-parse the project structure
- Update track information
- Resolve note-to-track associations
- Update plugin lists for @mentions

Parsing must happen both:

- **On project load**: Initial parse when plugin starts
- **Continuously**: Detect changes while user is editing

This detection mechanism must balance responsiveness with performance overhead.

### Requirements

1. Detect file modifications reliably
2. Low CPU overhead when idle
3. Cross-platform compatibility (macOS, Windows, Linux)
4. Acceptable latency (1-5 seconds)
5. Handle DAW-specific save behaviors (temp files, atomic writes)

### Options Considered

#### Option A: File System Watching (OS-level notifications)

- Use platform-specific APIs:
  - macOS: `FSEvents`
  - Windows: `ReadDirectoryChangesW`
  - Linux: `inotify`

**Pros:**

- Near-instant notification of changes
- No CPU overhead when idle (event-driven)
- Efficient

**Cons:**

- Complex platform-specific implementation
- Can miss rapid changes (event coalescing)
- Edge cases with temp files/renames (DAWs often save to temp → rename)
- Requires careful debouncing

#### Option B: Polling (check file modification time periodically) ✅

- Check `last_write_time` every N seconds using `std::filesystem`

**Pros:**

- Dead simple to implement
- Cross-platform (C++17 `std::filesystem`)
- No edge cases with temp files (check final file)
- Easy to test and debug

**Cons:**

- Latency (1-5 second delay before detecting change)
- Small CPU overhead from periodic checks
- Battery drain on laptops if polling too frequently

## Decision

We will implement **Option B: Polling with 2-second interval** for V1.

### Rationale

For V1, **simplicity and reliability trump performance**. Polling is:

- ✅ Easy to implement (single cross-platform code path)
- ✅ Reliable (no edge cases with DAW save patterns)
- ✅ Testable (deterministic behavior)
- ✅ Good enough (2s latency acceptable for note-taking use case)

**File system watching is deferred to V2** - only if profiling shows that polling has unacceptable impact.

### Implementation Details

```cpp
class ProjectWatcher {
private:
    std::filesystem::path project_file_;
    std::filesystem::file_time_type last_modified_;
    std::chrono::seconds poll_interval_{2}; // 2-second polling

public:
    void start(const std::filesystem::path& file) {
        last_modified_ = std::filesystem::last_write_time(file);

        // Spawn background thread
        std::thread([this]() {
            while (running_) {
                std::this_thread::sleep_for(poll_interval_);
                checkForChanges();
            }
        }).detach();
    }

    void checkForChanges() {
        auto current_time = std::filesystem::last_write_time(project_file_);

        if (current_time != last_modified_) {
            // File changed - reparse
            reparse();
            last_modified_ = current_time;
        }
    }
};
```

### Polling Interval Rationale

**Why 2 seconds?**

- Fast enough: Most users won't notice 2s delay
- Efficient: 0.5 checks/second = negligible CPU usage
- Battery-friendly: Low-frequency polling has minimal power impact

Alternatives considered:

- 1s: Marginally faster, 2x CPU overhead (not worth it)
- 5s: Too slow, noticeable lag
- 10s: Unacceptable for real-time workflow

### Profiling Hooks

Built-in profiling to measure actual performance:

```cpp
class PerformanceMonitor {
public:
    void recordMetric(const std::string& name,
                     std::chrono::microseconds duration);
    void exportToJSON(const std::filesystem::path& output);
};

// Usage
void ProjectWatcher::checkForChanges() {
    PerformanceMonitor::ScopedTimer timer(perf_monitor_, "project_parsing");
    // ... parsing logic
}
```

This allows us to **validate polling overhead in real-world usage** and decide whether to upgrade to file system watching in V2.

## Consequences

### Positive

- **Simple implementation**: Single cross-platform code path
- **Reliable**: No edge cases with DAW save patterns (temp files, atomic writes)
- **Testable**: Deterministic behavior, easy to mock
- **Cross-platform**: `std::filesystem::last_write_time` works everywhere
- **Profiling-ready**: Can measure actual overhead to inform V2 decision

### Negative

- **Latency**: 1-2 second delay before changes detected (avg 1.5s, max 2s)
- **CPU overhead**: Small but continuous (0.5 checks/second)
- **Battery impact**: Minimal but measurable on laptops
- **Not instantaneous**: File system events would be ~10x faster

### Performance Budget

Target overhead (to be validated via profiling):

- **CPU**: < 0.1% when idle (no changes)
- **Memory**: < 1MB for watcher thread
- **Latency**: < 3s average (2s poll + parse time)

If profiling shows these targets aren't met, we'll upgrade to file system watching in V2.

### Risks & Mitigation

**Risk**: 2s polling too slow for power users
**Mitigation**: Profiling will validate; can make interval configurable if needed

**Risk**: Continuous polling drains laptop battery
**Mitigation**: Monitor battery impact in testing; pause polling when DAW is backgrounded

**Risk**: Parse triggered unnecessarily (file metadata change, not content)
**Mitigation**: Also check file hash (SHA-256) if `last_write_time` changed

## Upgrade Path to V2 (File System Watching)

If profiling indicates polling is insufficient:

1. Implement file system watcher wrapper:

   ```cpp
   class FileSystemWatcher {
   public:
       virtual void watch(const std::filesystem::path& file,
                         std::function<void()> callback) = 0;
   };

   class FSEventsWatcher : public FileSystemWatcher { }; // macOS
   class Win32Watcher : public FileSystemWatcher { };    // Windows
   class InotifyWatcher : public FileSystemWatcher { };  // Linux
   ```

2. Keep polling as fallback (for platforms where FS watching fails)

3. Maintain same public API (transparent upgrade)

## Testing Strategy

**Unit tests:**

- Mock filesystem to simulate file changes
- Verify 2s polling interval
- Test parse triggering logic

**Integration tests:**

- Real DAW projects
- Measure actual latency (time from save → re-parse complete)
- Profile CPU/memory overhead over 1 hour session

**Performance tests:**

- Battery drain measurement (laptop)
- CPU usage over 8 hour session
- Compare polling vs idle baseline

## Related Decisions

- [ADR-003: Track Identification Strategy](ADR-003-track-identification-strategy.md) - What happens after re-parse
- Future ADR: File System Watcher Implementation (V2)

## References

- [Architecture Document - Section 4.4: Continuous Parsing](../architecture/note-plugin-arch-v1.md#44-continuous-parsing-file-watching)
- C++17 `std::filesystem` documentation
- Platform-specific FS event APIs (for V2 reference)
