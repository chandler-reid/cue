# ADR-009: Launch Mode Configuration

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team

## Context

The plugin can run in two modes:

1. **DAW Plugin**: Loaded by DAW (Ableton, Reaper, etc.)
2. **Standalone App**: Launched directly by user (double-click)

Different launch modes should show different default windows:

- **DAW Plugin** → HUD (lightweight, contextual notes)
- **Standalone** → Manager (full library management)

## Decision

Use **compile-time detection** with iPlug2's `APP_API` macro.

### Implementation

```cpp
WindowManager::LaunchMode mode;

#ifdef APP_API
    // Standalone app
    mode = WindowManager::LaunchMode::STANDALONE;
#else
    // DAW plugin
    mode = WindowManager::LaunchMode::DAW_PLUGIN;
#endif

window_manager_.initialize(mode);
```

### Window Launch Logic

```cpp
if (mode == DAW_PLUGIN) {
    open HUD window by default
    user can open Manager via button
} else {
    open Manager window by default
    user can open HUD via button
}
```

## Rationale

- ✅ Simple, reliable detection
- ✅ No runtime overhead
- ✅ Leverages iPlug2's existing build system
- ✅ Clear separation of concerns

## Alternatives Considered

- Runtime detection: Unnecessary complexity
- Command-line args: Not applicable for plugins
- Config file: Overkill for binary choice

## Consequences

**Positive:** Dead simple, no bugs, fast
**Negative:** Must rebuild for mode change (acceptable)

## References

- [ADR-001: Dual-Window Architecture](ADR-001-dual-window-architecture.md)
- [Architecture Document - Section 7.2](../architecture/note-plugin-arch-v1.md#72-iplug2-configuration-standalone-target)
