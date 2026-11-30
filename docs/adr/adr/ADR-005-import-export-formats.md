# ADR-005: Import/Export Formats

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team
**Related:** [Architecture Document v1.1](../architecture/note-plugin-arch-v1.md)

## Context

Users need to:

1. **Export notes** for backup, sharing, or use in other tools
2. **Import notes** from external sources (markdown files, previous exports)

The format choice impacts:

- Portability (can notes be used outside the plugin?)
- Readability (can users edit exported files manually?)
- Completeness (does format preserve all metadata?)
- Interoperability (can notes integrate with other tools?)

### Requirements

- Human-readable (users should be able to read/edit exports)
- Preserves metadata (timestamps, track associations, tags, mentions)
- Re-importable (can import exported notes back into plugin)
- Standard formats (no proprietary binary blobs)
- Platform-independent (works on macOS, Windows, Linux)

### Use Cases

**Export:**

- Backup before major DAW project changes
- Share notes with collaborators
- Print/PDF for session documentation
- Use in other note-taking apps (Obsidian, Notion, etc.)

**Import:**

- Restore from backup
- Migrate notes from another project
- Import session notes created externally (e.g., in text editor)

### Options Considered

| Format   | Readable | Metadata | Re-import | Std Format | Interop |
|----------|----------|----------|-----------|------------|---------|
| Markdown | ✅ Yes   | ⚠️ Partial | ✅ Yes   | ✅ Yes    | ✅ High |
| JSON     | ⚠️ Partial | ✅ Full  | ✅ Yes   | ✅ Yes    | ⚠️ Medium |
| Plain Text | ✅ Yes | ❌ No    | ⚠️ Limited | ✅ Yes    | ✅ High |
| PDF      | ✅ Yes   | ❌ No    | ❌ No     | ✅ Yes    | ❌ Low  |
| HTML     | ✅ Yes   | ⚠️ Partial | ❌ No     | ✅ Yes    | ⚠️ Medium |
| XML      | ❌ No    | ✅ Full  | ✅ Yes   | ✅ Yes    | ❌ Low  |

## Decision

We will support **two export formats** in V1:

### 1. Markdown (Primary format for human use) ✅

**Structure:**

```markdown
---
uuid: 550e8400-e29b-41d4-a716-446655440000-1696723200-a3f2
created: 2025-10-07T14:30:00Z
modified: 2025-10-07T15:45:00Z
tags: [mixing, bass, important]
track: Bass Guitar
time_range: 45.2s - 67.8s
---

# Note about bass EQ

The bass guitar needs a high-pass filter at 40Hz to clean up low-end rumble.
Also, boost 2-3dB at 200Hz for warmth.

---

### References
- @Serum on Bass
- @FabFilter Pro-Q 3 on Bass
```

**Rationale:**

- ✅ **Human-readable**: Users can read/edit in any text editor
- ✅ **YAML frontmatter**: Standard metadata format (used by Jekyll, Hugo, Obsidian)
- ✅ **Interoperable**: Works with Obsidian, Notion, VS Code, GitHub
- ✅ **Re-importable**: Parse frontmatter on import to restore metadata
- ⚠️ **Partial metadata**: Some fields (track UUID, bar/beat positions) in frontmatter but not visible in rendered view

### 2. JSON (Structured format for completeness) ✅

**Structure:**

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000-1696723200-a3f2",
  "author_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "project_uuid": "ableton-project-uuid",
  "content": "The bass guitar needs a high-pass filter...",
  "content_markdown": "The bass guitar needs a high-pass filter...",
  "created_at": 1696723200,
  "modified_at": 1696726500,
  "tags": ["mixing", "bass", "important"],
  "track_uuid": "ableton-track-uuid",
  "track_name": "Bass Guitar",
  "track_position": 3,
  "time_start_seconds": 45.2,
  "time_end_seconds": 67.8,
  "bar_start": 12,
  "beat_start": 1.0,
  "bar_end": 17,
  "beat_end": 3.5,
  "mentions": [
    {
      "type": "plugin",
      "name": "Serum on Bass"
    },
    {
      "type": "plugin",
      "name": "FabFilter Pro-Q 3 on Bass"
    }
  ]
}
```

**Rationale:**

- ✅ **Complete metadata**: Every field preserved exactly
- ✅ **Machine-readable**: Easy to parse programmatically
- ✅ **Re-importable**: Perfect round-trip (export → import preserves everything)
- ✅ **Standard format**: JSON is universal
- ❌ **Not human-friendly**: Not meant for manual editing

### Import Support

V1 will support importing:

- ✅ **Markdown files** (with or without YAML frontmatter)
- ✅ **Plain text files** (imported as basic notes without metadata)
- ✅ **JSON files** (for re-importing exports)

### Formats Deferred to V2

- **PDF**: Export only, no import (requires PDF generation library)
- **HTML**: Export only, styled rendering (requires HTML templating)

## Consequences

### Positive

- **Best of both worlds**: Markdown for users, JSON for machines
- **Interoperability**: Markdown works with Obsidian, Notion, VS Code, GitHub
- **Backup-friendly**: JSON provides perfect round-trip for disaster recovery
- **Collaboration**: Users can share markdown notes via email, Slack, etc.
- **Standard formats**: No custom parsers needed outside plugin

### Negative

- **Two export paths**: Must maintain both markdown and JSON exporters
- **Import complexity**: Must handle multiple formats (markdown, JSON, plain text)
- **Markdown limitations**: Some metadata hidden in frontmatter (not visible in rendered view)

### Export Workflows

**Markdown (default for users):**

```text
User Action: "Export for collaboration"
Output: One .md file per note
Use Case: Share via email, edit in Obsidian, commit to Git
```

**JSON (default for backup):**

```text
User Action: "Export for backup"
Output: One .json file with array of all notes
Use Case: Restore notes after plugin reset, migrate to new machine
```

### Import Workflows

**Markdown import:**

```text
User Action: "Import markdown notes"
Plugin:
  1. Parse YAML frontmatter (if present)
  2. Extract metadata (tags, track, time range)
  3. Create note with metadata
  4. Add to current project
```

**JSON import:**

```text
User Action: "Import from backup"
Plugin:
  1. Parse JSON
  2. Check if note UUID already exists
     - If yes: Ask user to overwrite or skip
     - If no: Create new note
  3. Restore all metadata exactly
```

**Plain text import:**

```text
User Action: "Import text file"
Plugin:
  1. Read file content
  2. Create note with content
  3. No metadata (user can add manually)
```

## Frontmatter Parsing

We'll use a simple YAML parser for frontmatter. Alternative: use `yaml-cpp` library.

```cpp
std::pair<nlohmann::json, std::string> parseFrontmatter(const std::string& content) {
    // Find --- ... --- block at start of file
    // Parse as YAML → convert to JSON
    // Return (metadata, body_content)
}
```

## UI Integration

**Export dialog:**

- Format dropdown: "Markdown (.md)" or "JSON (.json)"
- Scope: "Single note" or "All notes" or "Selected notes"
- Include checkbox: "Include metadata in frontmatter" (markdown only)
- Output: File picker (save location)

**Import dialog:**

- File picker: Filter by .md, .json, .txt
- Options: "Add to folder" dropdown, "Auto-tag with" input
- Preview: Show what will be imported before confirming

## Testing Strategy

**Export tests:**

- Round-trip: Export → Import → Verify identical
- Edge cases: Empty notes, notes with special characters, very long notes
- Markdown rendering: Verify frontmatter parses correctly in external tools

**Import tests:**

- Various markdown formats (with/without frontmatter)
- Malformed JSON (should show error, not crash)
- Large batch imports (100+ notes)

## Related Decisions

- [ADR-008: UI Technology Stack](ADR-008-ui-technology-stack.md) - Export/Import UI components
- Future ADR: PDF Export (V2)

## References

- [Architecture Document - Section 9: Import/Export System](../architecture/note-plugin-arch-v1.md#9-importexport-system)
- YAML Frontmatter Spec (Jekyll/Hugo)
- Obsidian Markdown Format
