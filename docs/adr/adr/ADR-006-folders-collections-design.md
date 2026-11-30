# ADR-006: Folders vs Collections Design

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team
**Related:** [Architecture Document v1.1](../architecture/note-plugin-arch-v1.md)

## Context

Users need ways to organize notes beyond simple tagging. Two organizational paradigms emerged during design:

1. **Folders**: Hierarchical organization (like filesystem directories)
2. **Collections**: Cross-cutting groups (like playlists)

### User Needs

- **Project-specific organization**: "All mixing notes for this project"
- **Cross-project themes**: "All bass mixing notes across all projects"
- **Nested categories**: "Mixing > EQ > Bass" hierarchy
- **Multiple categorizations**: A note about bass EQ could be in both "Mixing notes" and "Bass techniques"

### The Question

Should we provide folders, collections, both, or neither?

### Options Considered

#### Option A: Tags Only

- Use tags as the sole organization method
- Pros: Simple, flexible, no hierarchy complexity
- Cons: Tags don't provide structure; hard to browse

#### Option B: Folders Only

- Hierarchical folders like a filesystem
- Pros: Familiar, structured
- Cons: Can't put note in multiple folders; rigid hierarchy

#### Option C: Collections Only

- Flat collections (like Spotify playlists)
- Pros: Flexible, notes can be in multiple collections
- Cons: No hierarchy; can become messy with many collections

**Option D: Both Folders and Collections** ✅

- Folders for hierarchical, project-specific organization
- Collections for cross-project, thematic grouping
- Pros: Maximum flexibility; supports both use cases
- Cons: More complex; two systems to manage

## Decision

We will implement **Option D: Both Folders and Collections**.

### Rationale

Users have **two distinct organizational needs**:

1. **Hierarchical, project-scoped**: "Within this Ableton project, organize notes by topic"
   → **Folders solve this**

2. **Cross-project, thematic**: "All my notes about bass across every project I've ever worked on"
   → **Collections solve this**

These needs are orthogonal and both valuable. Trying to force-fit one into the other would compromise usability.

## Design Details

### Folders

**Characteristics:**

- **Hierarchical**: Folders can contain sub-folders (tree structure)
- **Project-scoped**: Folders exist within a single DAW project
- **Single membership**: A note can be in multiple folders (many-to-many via junction table)
- **Nested**: Maximum depth of 10 levels (prevents infinite nesting issues)

**Use Cases:**

- "Mixing notes" > "Drums" > "Kick"
- "Songwriting ideas" > "Verse" > "Melody"
- "Production notes" > "Vocal chain"

**Schema:**

```sql
CREATE TABLE folders (
    id INTEGER PRIMARY KEY,
    uuid TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    parent_folder_id INTEGER,  -- NULL = root folder
    project_uuid TEXT,         -- Which project this belongs to
    color TEXT,
    FOREIGN KEY (parent_folder_id) REFERENCES folders(id) ON DELETE CASCADE
);

CREATE TABLE note_folders (
    note_id INTEGER NOT NULL,
    folder_id INTEGER NOT NULL,
    PRIMARY KEY (note_id, folder_id)
);
```

### Collections

**Characteristics:**

- **Flat**: Collections don't nest (avoids complexity)
- **Cross-project**: A collection can contain notes from multiple projects
- **Multiple membership**: A note can be in multiple collections
- **Thematic**: Organized by topic, not by project

**Use Cases:**

- "Best mixing techniques" (notes from every project)
- "Reference tracks" (across all sessions)
- "Client feedback" (all projects with client X)

**Schema:**

```sql
CREATE TABLE collections (
    id INTEGER PRIMARY KEY,
    uuid TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    description TEXT,
    color TEXT
);

CREATE TABLE note_collections (
    note_id INTEGER NOT NULL,
    collection_id INTEGER NOT NULL,
    PRIMARY KEY (note_id, collection_id)
);
```

### Comparison

| Feature | Folders | Collections |
|---------|---------|-------------|
| Hierarchy | ✅ Yes (nested) | ❌ No (flat) |
| Scope | Single project | Cross-project |
| Membership | Many-to-many | Many-to-many |
| Use Case | Project organization | Thematic grouping |
| Example | "Mixing > Drums > Kick" | "Bass techniques everywhere" |

## Consequences

### Positive

- **Flexibility**: Users can organize in two orthogonal dimensions
- **Discoverability**: Folders provide browseable structure
- **Knowledge management**: Collections build cross-project knowledge base
- **No compromise**: Each system solves its use case optimally

### Negative

- **Complexity**: Two organizational systems to learn/maintain
- **UI space**: Manager window sidebar needs sections for both
- **Potential confusion**: Users might not understand when to use folders vs collections

### Risks & Mitigation

**Risk**: Users confused about difference between folders and collections
**Mitigation**: Clear onboarding; examples in UI; tooltips explaining difference

**Risk**: Users overuse one system, ignore the other
**Mitigation**: That's okay! Some users may only use folders, others only collections. Both are optional.

**Risk**: Maintenance burden of two systems
**Mitigation**: Similar code paths; shared patterns for CRUD operations

## UI Design Implications

### Manager Window Sidebar

```ASCII
Projects
  ├─ Current Project
  └─ Other Projects

Folders (Project: Current)
  ├─ 📁 Mixing Notes
  │   ├─ 📁 Drums
  │   └─ 📁 Bass
  ├─ 📁 Songwriting
  └─ + New Folder

Collections (All Projects)
  ├─ 📚 Best Techniques
  ├─ 📚 Reference Tracks
  └─ + New Collection

Tags
  ├─ 🏷️ mixing (42)
  ├─ 🏷️ bass (28)
  └─ 🏷️ important (15)
```

### Visual Distinction

- **Folders**: 📁 Folder icon, indented tree view
- **Collections**: 📚 Books icon, flat list
- **Color coding**: User can assign colors to both

## Alternative Considered: Smart Collections

**Concept**: Collections that automatically populate based on rules (like smart playlists)

Example: "All notes tagged 'mixing' from last 30 days"

**Decision**: Deferred to V2

- Adds significant complexity
- Query builder UI required
- V1 users can manually curate collections

## Related Decisions

- [ADR-001: Dual-Window Architecture](ADR-001-dual-window-architecture.md) - Manager window displays both
- [ADR-002: UUID Management Strategy](ADR-002-uuid-management-strategy.md) - Folders and collections use UUIDs

## References

- [Architecture Document - Section 8.3: Folder & Collection Management](../architecture/note-plugin-arch-v1.md#83-folder--collection-management)
- User Research: Note organization patterns in music production
