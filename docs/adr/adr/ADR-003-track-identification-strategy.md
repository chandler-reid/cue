# ADR-003: Track Identification Strategy

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team
**Related:** [Architecture Document v1.1](../architecture/note-plugin-arch-v1.md)

## Context

Notes can be scoped to specific tracks in a DAW project. When a user moves, reorders, or renames tracks, we need to maintain the association between notes and their intended tracks.

Different DAWs provide different levels of track identification support:

- **Ableton Live**: ✅ Stable track UUIDs
- **Reaper**: ✅ Track GUIDs
- **Logic Pro**: ❌ Unreliable or absent track IDs
- **Pro Tools**: ✅ Track IDs
- **FL Studio**: ❌ No stable IDs (older versions)
- **Bitwig**: ✅ Track UUIDs

### The Challenge

If a user:

1. Creates a note on "Bass Track" (Track #3)
2. Inserts a new track above it
3. "Bass Track" is now Track #4

Without proper identification, the note would now point to the wrong track.

### Options Considered

#### Option A: Track Position Only

- Store only track index (0, 1, 2, ...)
- Pros: Simple, works with all DAWs
- Cons: ❌ Breaks on reordering/insertion

#### Option B: Track Name Only

- Store only track name string
- Pros: Intuitive, human-readable
- Cons: ❌ Breaks on rename; ambiguous if multiple tracks have same name

#### Option C: UUID Only

- Store only DAW's native track UUID (when available)
- Pros: Gold standard, stable across changes
- Cons: ❌ Not supported by all DAWs (Logic, FL Studio)

#### Option D: Hybrid Strategy with Fallbacks ✅

- Use UUID when available
- Fall back to position with warning
- Allow manual re-linking for unresolved tracks
- Pros: Best balance of stability and compatibility
- Cons: More complex resolution logic

#### Option E: Fuzzy Matching** (considered but rejected)

- Match by name similarity, track color, plugins, etc.
- Pros: Could handle renames and reorders
- Cons: False positives, computational overhead, complexity

## Decision

We will implement **Option D: Hybrid Strategy with Fallbacks**.

### Resolution Strategy

```text
1. Try UUID/GUID match (if DAW provides stable IDs)
   → If found: Mark as RESOLVED
   → Continue to step 2

2. Fall back to position match
   → If track at position exists: Mark as WARNING
   → Update note with current track info
   → Show warning in UI: "Track may have changed"
   → Continue to step 3

3. If no match: Mark as UNRESOLVED
   → Show error in UI: "Track not found"
   → Provide manual re-linking interface
```

### Track Resolution Status Enum

```cpp
enum class TrackResolutionStatus {
    RESOLVED = 0,   // UUID match - confident
    WARNING = 1,    // Position match - may be wrong
    UNRESOLVED = 2  // No match - needs manual fix
};
```

### What We Store (per note)

```sql
track_uuid TEXT,                   -- DAW's native UUID (nullable)
track_name TEXT,                   -- Track name for display/fallback
track_position INTEGER,            -- Track index (0-based)
track_resolution_status INTEGER    -- Resolution status
```

### Why We Excluded Fuzzy Matching (for V1)

Fuzzy matching was considered but **excluded from V1** because:

- **Complexity**: Requires sophisticated algorithms (string similarity, confidence scoring)
- **False positives**: "Bass 1" vs "Bass 2" could match incorrectly
- **Computational overhead**: Must run on every parse
- **Ambiguity handling**: Requires user intervention anyway when confidence is low
- **Diminishing returns**: UUID + position fallback covers 90% of cases

Fuzzy matching may be reconsidered for **V2** if user feedback indicates significant pain points with the hybrid strategy.

## Consequences

### Positive

- **Best of both worlds**: Stable UUID tracking where available, graceful degradation elsewhere
- **User visibility**: Users see when track associations are uncertain (WARNING status)
- **Manual control**: Users can re-link unresolved notes via UI
- **Cross-DAW compatibility**: Works with both UUID-enabled and non-UUID DAWs

### Negative

- **Multi-step resolution logic**: More complex than single-method approaches
- **User burden**: Some cases require manual re-linking
- **UI complexity**: Must show resolution status and provide re-linking interface

### DAW Support Matrix

| DAW            | UUID Support | V1 Experience                                  |
|----------------|--------------|------------------------------------------------|
| Ableton Live   | ✅ Yes       | Best: Stable tracking via UUID                 |
| Reaper         | ✅ Yes       | Best: Stable tracking via GUID                 |
| Pro Tools      | ✅ Yes       | Best: Stable tracking via Track ID             |
| Bitwig         | ✅ Yes       | Best: Stable tracking via UUID                 |
| Logic Pro      | ❌ No        | Good: Position fallback with warnings          |
| FL Studio      | ❌ No        | Good: Position fallback with warnings          |

### Risks & Mitigation

**Risk**: Users frustrated by WARNING status false alarms
**Mitigation**: Clear messaging; option to "Trust this track" to upgrade WARNING → RESOLVED

**Risk**: Manual re-linking is tedious for many notes
**Mitigation**: Bulk re-linking tool in Manager window; suggest track based on name similarity

## UI/UX Implications

### HUD Display

- **RESOLVED**: Show note normally
- **WARNING**: Yellow indicator, tooltip "Track may have changed"
- **UNRESOLVED**: Red indicator, show re-link button

### Manager Window

- Filter by resolution status
- Bulk re-linking tool for unresolved notes
- Option to dismiss warnings (trust current track)

## Future Enhancements (V2+)

If user feedback indicates issues with current strategy:

1. **Fuzzy matching**: Add as optional fallback between UUID and position
2. **User-defined rules**: "Always match tracks by name pattern"
3. **Track history**: Log track renames/moves to improve matching

## Related Decisions

- [ADR-004: File Change Detection Method](ADR-004-file-change-detection.md) - Triggers re-parsing and resolution
- Future ADR: Track Resolution UI Design

## References

- [Architecture Document - Section 5.2: Track Resolution System](../architecture/note-plugin-arch-v1.md#52-track-resolution-system)
- DAW Project File Format Documentation (per-DAW)
