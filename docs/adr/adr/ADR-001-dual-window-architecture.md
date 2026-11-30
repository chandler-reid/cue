# ADR-001: Dual-Window Architecture

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team
**Related:** [Architecture Document v1.1](../architecture/note-plugin-arch-v1.md)

## Context

The note-taking plugin needs two distinct user interfaces:

1. **HUD (Heads-Up Display)**: A lightweight, contextual view for taking quick notes while working in the DAW
2. **Manager**: A full-featured library interface for organizing, searching, and managing all notes

Users need to access both interfaces at different times for different workflows. We considered several approaches for how these interfaces should relate to each other.

### Options Considered

#### Option A: Separate Plugin Instances

- Two completely separate plugins (HUD plugin and Manager plugin)
- Pros: Clean separation, independent installation
- Cons: Double the installation/maintenance burden, potential state synchronization issues

#### Option B: Single Plugin, Multiple Windows** ✅

- One plugin that can open multiple windows based on context
- Pros: Single installation, unified state, flexible window management
- Cons: More complex window lifecycle management

#### Option C: Tabs/Views within Single Window**

- One plugin window with tabs for "HUD" and "Manager" views
- Pros: Simplest architecture
- Cons: Can't have HUD floating while managing library

## Decision

We will implement **Option B: Single Plugin, Multiple Windows**.

### Implementation Details

- **Single iPlug2 plugin** with dual-window capability
- **Launch mode detection**:
  - When launched as DAW plugin → Opens HUD window by default
  - When launched as standalone app → Opens Manager window by default
- **Window transitions**:
  - HUD has "Manage Notes" button → Opens Manager window
  - Manager has button to open HUD (when in standalone mode)
- **Shared state**: Both windows access the same SQLite database and note engine

### Window Characteristics

**HUD Window:**

- Minimal, focused interface
- Shows contextually relevant notes (based on playhead position)
- Quick note creation
- Can toggle between docked (inside plugin) and floating (OS-level window)

**Manager Window:**

- Full-featured library interface
- Search, filter, bulk operations
- Folder and collection management
- Import/export functionality
- Settings/preferences

## Consequences

### Positive

- **Single installation**: Users only install one plugin
- **Shared state**: No synchronization issues between windows
- **Flexible workflow**: Users can open windows as needed without managing multiple plugins
- **iPlug2 standalone support**: Can leverage built-in standalone app capability

### Negative

- **Complex window lifecycle**: Need to track which windows are open and manage their lifecycles
- **Platform-specific challenges**: Window management differs between macOS, Windows, and Linux
- **Memory overhead**: Two UI instances in memory (though can lazy-load)

### Risks & Mitigation

**Risk**: Window state confusion (user loses track of which window is open)
**Mitigation**: Clear visual distinction between HUD and Manager; persistent window preferences

**Risk**: Platform-specific window management bugs
**Mitigation**: Extensive testing on all three platforms; use platform-native APIs

## Related Decisions

- [ADR-008: UI Technology Stack](ADR-008-ui-technology-stack.md) - How windows are rendered
- [ADR-009: Launch Mode Configuration](ADR-009-launch-mode-configuration.md) - How launch mode is detected

## References

- iPlug2 Standalone App Documentation
- [Architecture Document - Section 7: Dual-Window Architecture](../architecture/note-plugin-arch-v1.md#7-dual-window-architecture)
