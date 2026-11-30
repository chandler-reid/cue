# Import/Export System - Requirements Document

**Component:** Note Import/Export Engine
**Version:** 1.0
**Last Updated:** 2025-10-07
**Owner:** Core Engine Team
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

The Import/Export System enables users to move notes in and out of the plugin, supporting backup, sharing, migration between projects, and integration with external tools. This system preserves note content, metadata, and structure while maintaining data integrity.

### 1.2 Scope

- **In Scope:**
  - Export notes to Markdown and JSON formats
  - Import notes from Markdown, plain text, and JSON files
  - Single note and batch (multi-note) operations
  - Metadata preservation (timestamps, tags, track references)
  - YAML frontmatter parsing for Markdown files
  - Folder structure preservation in exports
  - Import conflict resolution (duplicate UUIDs)
  - File encoding handling (UTF-8)
  - Progress reporting for batch operations

- **Out of Scope (V1):**
  - PDF export
  - HTML export
  - CSV/Excel export
  - Import from other note-taking apps (Notion, Evernote, etc.)
  - Cloud storage integration (direct upload to GCP)
  - Automatic scheduled exports
  - Selective field export (user chooses which metadata to include)
  - Export templates/themes

### 1.3 Dependencies

- SQLite database (note storage)
- nlohmann/json (JSON parsing)
- File I/O libraries (std::filesystem)
- Optional: yaml-cpp (for robust YAML frontmatter parsing)

---

## 2. Functional Requirements - Export

### 2.1 Export Formats

**REQ-EXPORT-001: Markdown Format Support**

- **Priority:** P0 (Must Have)
- **Description:** Export notes as Markdown files with YAML frontmatter
- **Acceptance Criteria:**
  - Each note exports to individual `.md` file
  - Filename format: `<note_uuid>.md` or `<sanitized_note_title>.md` (user configurable)
  - YAML frontmatter contains metadata (see REQ-EXPORT-010)
  - Markdown content is properly escaped and formatted
  - Support UTF-8 encoding
- **Rationale:** Markdown is human-readable, editable, and compatible with many tools

**REQ-EXPORT-002: JSON Format Support**

- **Priority:** P0 (Must Have)
- **Description:** Export notes as JSON files for structured data backup
- **Acceptance Criteria:**
  - Single note: individual `.json` file
  - Multiple notes: single `.json` file with array of note objects
  - Schema is well-defined and versioned (see section 5.1)
  - Pretty-printed with 2-space indentation
  - Support UTF-8 encoding
- **Rationale:** JSON is machine-readable, ideal for backup/restore and future cloud sync

**REQ-EXPORT-003: Format Selection**

- **Priority:** P0 (Must Have)
- **Description:** User can choose export format (Markdown or JSON)
- **Acceptance Criteria:**
  - Manager window presents format dropdown/radio buttons
  - Default format is user-configurable via preferences
  - Format is remembered between sessions
- **Rationale:** Different use cases require different formats

### 2.2 Export Scope

**REQ-EXPORT-010: Single Note Export**

- **Priority:** P0 (Must Have)
- **Description:** Export a single selected note
- **Acceptance Criteria:**
  - Right-click note in Manager → "Export Note..."
  - User chooses format and destination folder
  - Export creates single file (`.md` or `.json`)
  - Success confirmation shown in UI
- **Rationale:** Common workflow for sharing specific notes

**REQ-EXPORT-011: Multi-Note Export**

- **Priority:** P0 (Must Have)
- **Description:** Export multiple selected notes simultaneously
- **Acceptance Criteria:**
  - Select multiple notes → "Export Selected..."
  - User chooses format and destination folder
  - Markdown: Creates one `.md` file per note in destination folder
  - JSON: Creates single `.json` file containing array of notes
  - Progress indicator for > 10 notes
  - Partial failure handling (some notes export, others fail)
- **Rationale:** Efficient bulk operations

**REQ-EXPORT-012: Project Export**

- **Priority:** P1 (Should Have)
- **Description:** Export all notes for a specific project
- **Acceptance Criteria:**
  - Filter by project → "Export All Notes..."
  - Creates subfolder named after project
  - Includes all notes associated with that project
  - Preserves folder structure if notes are in folders (see REQ-EXPORT-020)
- **Rationale:** Project-level backup and migration

**REQ-EXPORT-013: Folder Export**

- **Priority:** P1 (Should Have)
- **Description:** Export all notes in a specific folder (and subfolders)
- **Acceptance Criteria:**
  - Right-click folder → "Export Folder..."
  - Recreates folder hierarchy in export destination
  - Includes notes from nested subfolders
  - Option to flatten structure (no subfolders)
- **Rationale:** Organized note management

**REQ-EXPORT-014: Collection Export**

- **Priority:** P1 (Should Have)
- **Description:** Export all notes in a collection
- **Acceptance Criteria:**
  - Right-click collection → "Export Collection..."
  - Notes from all projects included
  - Metadata indicates which project each note came from
- **Rationale:** Cross-project note grouping

### 2.3 Metadata Preservation

**REQ-EXPORT-020: Metadata in Markdown (YAML Frontmatter)**

- **Priority:** P0 (Must Have)
- **Description:** Preserve note metadata in YAML frontmatter
- **Acceptance Criteria:**
  - Frontmatter includes:
    - `uuid`: Note UUID
    - `created`: ISO 8601 timestamp
    - `modified`: ISO 8601 timestamp
    - `tags`: Array of tag strings
    - `project`: Project name (optional: project UUID)
    - `track`: Track name (if note is track-scoped)
    - `time_range`: Time range in seconds (if note is time-scoped)
    - `bar_range`: Bar/beat range (if applicable)
  - Frontmatter delimited by `---` lines
  - YAML is valid and parseable by standard libraries
- **Example:**

  ```yaml
  ---
  uuid: 550e8400-e29b-41d4-a716-446655440000
  created: 2025-10-07T14:30:00Z
  modified: 2025-10-07T15:45:00Z
  tags: [mixing, vocal, reference]
  project: My Song v3
  track: Lead Vocals
  time_range: 45.5s - 78.2s
  bar_range: 12.1 - 20.3
  ---

  Remember to add more reverb to the vocal in the chorus. Reference track: "Example Song"

  @FabFilter Pro-R on Lead Vocals
  ```

- **Rationale:** Preserves context for re-import and external tools

**REQ-EXPORT-021: Metadata in JSON**

- **Priority:** P0 (Must Have)
- **Description:** Preserve all note fields in JSON export
- **Acceptance Criteria:**
  - JSON includes all database fields (see schema in 5.1)
  - Timestamps as Unix epoch integers (for compatibility)
  - Optional: Include ISO 8601 timestamps as alternate fields
  - Related data (mentions, folders, collections) included
- **Rationale:** Complete data backup for restore operations

**REQ-EXPORT-022: Mention Expansion**

- **Priority:** P1 (Should Have)
- **Description:** Include structured mention data in exports
- **Acceptance Criteria:**
  - Markdown: Mentions listed in "References" section at bottom
  - JSON: Mentions array with full metadata
  - Preserves mention type (track vs plugin)
  - Preserves mention position in note content
- **Rationale:** Maintains note context when @mentions can't be resolved

### 2.4 File Organization

**REQ-EXPORT-030: Output Directory Structure**

- **Priority:** P1 (Should Have)
- **Description:** Organize exported files in logical directory structure
- **Acceptance Criteria:**
  - User-selectable: flat (all files in one folder) or hierarchical
  - Hierarchical mode recreates folder structure from Manager window
  - Subfolder names match folder names in database
  - Max 10 levels deep (prevents path length issues)
- **Example Hierarchical:**

  ```
  exported_notes/
  ├── Project_Notes/
  │   ├── Mixing/
  │   │   ├── note1.md
  │   │   └── note2.md
  │   └── Arrangement/
  │       └── note3.md
  └── General_Ideas/
      └── note4.md
  ```

- **Rationale:** Maintains organizational structure

**REQ-EXPORT-031: Filename Generation**

- **Priority:** P0 (Must Have)
- **Description:** Generate safe, readable filenames for exported notes
- **Acceptance Criteria:**
  - Default format: `<project_name>_<note_title>.md` (human-friendly)
    - Project name: From project metadata, sanitized
    - Note title: First line of content (up to 50 chars) OR "note_YYYYMMDD_HHMMSS" if empty
    - Example: `MySong_v3_Vocal_reverb_idea.md`
  - Alternative format (user-configurable): `<note_uuid>.md` (guaranteed unique)
  - Sanitize filenames: remove `/\:*?"<>|` characters, replace spaces with underscores
  - Truncate long filenames to 200 characters (leaves room for duplicate suffixes)
  - Handle duplicate filenames by appending `_001`, `_002`, etc.
  - Preserve UTF-8 characters where filesystem allows (accents, etc.)
- **Rationale:** Human-friendly filenames aid organization and external editing

**REQ-EXPORT-032: Manifest File**

- **Priority:** P2 (Nice to Have)
- **Description:** Include manifest file describing export contents
- **Acceptance Criteria:**
  - Manifest is `export_manifest.json` in root of export folder
  - Contains: export date, plugin version, note count, format
  - Lists all exported files with UUIDs
- **Rationale:** Helps with re-import and validation

### 2.5 Export Options

**REQ-EXPORT-040: User-Configurable Options**

- **Priority:** P1 (Should Have)
- **Description:** UI provides export customization options
- **Acceptance Criteria:**
  - Format selection (Markdown, JSON)
  - Include metadata (yes/no)
  - Include mentions (yes/no, expand to references)
  - Include folder structure (hierarchical/flat)
  - Filename format (UUID or content-based)
  - Destination folder (file picker)
- **Rationale:** Flexibility for different use cases

**REQ-EXPORT-041: Export Presets**

- **Priority:** P2 (Nice to Have)
- **Description:** Save/load export configurations as presets
- **Acceptance Criteria:**
  - User can save current export options as named preset
  - Presets stored in user preferences
  - Quick selection from dropdown in export dialog
  - Example presets: "Backup (Full)", "Share (Minimal)", "Migration (JSON)"
- **Rationale:** Streamlines repeated exports

### 2.6 Export Error Handling

**REQ-EXPORT-050: Graceful Failure Handling**

- **Priority:** P0 (Must Have)
- **Description:** Handle export errors without data loss
- **Acceptance Criteria:**
  - Disk full: Abort export, show error, don't create partial files
  - Permission denied: Show error, offer to choose different folder
  - Individual note failure: Continue exporting other notes, report failures
  - Invalid characters in filename: Auto-sanitize and continue
  - File already exists: Prompt user (overwrite/skip/rename)
- **Rationale:** Prevents data corruption and frustrating failures

**REQ-EXPORT-051: Export Validation**

- **Priority:** P1 (Should Have)
- **Description:** Verify exported files are valid and complete
- **Acceptance Criteria:**
  - After export, verify file exists and is readable
  - For JSON: Validate JSON is well-formed
  - For Markdown: Verify frontmatter is parseable YAML
  - Report validation failures to user
- **Rationale:** Catch corruption before user loses data

---

## 3. Functional Requirements - Import

### 3.1 Import Formats

**REQ-IMPORT-001: Markdown Import**

- **Priority:** P0 (Must Have)
- **Description:** Import notes from Markdown files
- **Acceptance Criteria:**
  - Parse YAML frontmatter for metadata
  - Extract content body (everything after frontmatter)
  - Support notes without frontmatter (treat as plain content)
  - Handle malformed YAML gracefully (log warning, import content only)
- **Rationale:** Primary use case for external note creation

**REQ-IMPORT-002: Plain Text Import**

- **Priority:** P0 (Must Have)
- **Description:** Import notes from plain text files (`.txt`)
- **Acceptance Criteria:**
  - Entire file content becomes note content
  - No metadata extracted (user manually adds later)
  - Generate new UUID
  - Auto-detect encoding (UTF-8 preferred)
- **Rationale:** Simple note import from any text editor

**REQ-IMPORT-003: JSON Import**

- **Priority:** P0 (Must Have)
- **Description:** Import notes from JSON files (exported from plugin)
- **Acceptance Criteria:**
  - Parse JSON schema (see 5.1)
  - Validate JSON structure before import
  - Handle single note or array of notes
  - Preserve all metadata fields
- **Rationale:** Restore from backup, migrate between machines

### 3.2 Import Scope

**REQ-IMPORT-010: Single File Import**

- **Priority:** P0 (Must Have)
- **Description:** Import a single note file
- **Acceptance Criteria:**
  - File picker allows `.md`, `.txt`, `.json` extensions
  - Import button in Manager window
  - Success message shows note title/UUID
- **Rationale:** Common workflow for individual note import

**REQ-IMPORT-011: Batch Import (Directory)**

- **Priority:** P1 (Should Have)
- **Description:** Import all compatible files from a directory
- **Acceptance Criteria:**
  - User selects folder (not individual files)
  - Recursively scan for `.md`, `.txt`, `.json` files
  - Import all found files
  - Progress indicator for > 10 files
  - Summary report: X successful, Y failed
- **Rationale:** Efficient bulk import (e.g., restoring backup)

**REQ-IMPORT-012: Drag-and-Drop Import**

- **Priority:** P2 (Nice to Have)
- **Description:** Drag files from OS file manager into Manager window to import
- **Acceptance Criteria:**
  - Drop zone in Manager window
  - Visual feedback on hover
  - Handles single or multiple files
- **Rationale:** Improved UX for power users

### 3.3 Import Options

**REQ-IMPORT-020: Project Assignment**

- **Priority:** P0 (Must Have)
- **Description:** User specifies which project imported notes belong to
- **Acceptance Criteria:**
  - Import dialog shows project dropdown
  - Default: Current project (if Manager opened from DAW plugin)
  - Option: Create new project for imports
  - Can override project UUID from frontmatter (user choice)
- **Rationale:** Notes must be associated with a project

**REQ-IMPORT-021: Folder Assignment**

- **Priority:** P1 (Should Have)
- **Description:** User can assign imported notes to a folder
- **Acceptance Criteria:**
  - Import dialog shows folder dropdown/tree
  - Default: Root (no folder)
  - Option: Create new folder during import
  - Batch import: All notes go to same folder OR preserve hierarchy (if directory structure matches)
- **Rationale:** Organize imported notes immediately

**REQ-IMPORT-022: Tag Application**

- **Priority:** P1 (Should Have)
- **Description:** Auto-tag imported notes
- **Acceptance Criteria:**
  - User can specify tags to apply to all imported notes
  - Tags append to existing tags from frontmatter (no overwrite)
  - Example use case: Tag all imports with "imported-2025-10-07"
- **Rationale:** Makes imported notes easy to find and manage

**REQ-IMPORT-023: Frontmatter Parsing Behavior**

- **Priority:** P0 (Must Have)
- **Description:** Control how frontmatter metadata is used
- **Acceptance Criteria:**
  - Option: "Preserve frontmatter metadata" (use timestamps, UUID, etc. from file)
  - Option: "Ignore frontmatter metadata" (generate new UUID, current timestamp)
  - Default: Preserve metadata for JSON, ignore for Markdown (unless user overrides)
- **Rationale:** Different workflows need different behaviors

### 3.4 UUID Conflict Resolution

**REQ-IMPORT-030: Duplicate UUID Detection**

- **Priority:** P0 (Must Have)
- **Description:** Detect when imported note UUID already exists in database
- **Acceptance Criteria:**
  - Before inserting, check if UUID exists
  - If exists: Prompt user with 3 options (see REQ-IMPORT-031)
- **Rationale:** Prevent data corruption and user confusion

**REQ-IMPORT-031: UUID Conflict Resolution Strategies**

- **Priority:** P0 (Must Have)
- **Description:** User chooses how to handle duplicate UUIDs
- **Acceptance Criteria:**
  - **Option 1: Skip** - Don't import this note, leave existing note unchanged
  - **Option 2: Overwrite** - Replace existing note with imported note (update all fields)
  - **Option 3: Create New** - Generate new UUID, import as separate note
  - User choice applies to current import only OR applies to all conflicts in batch (checkbox: "Apply to all")
- **Rationale:** Covers all reasonable use cases

**REQ-IMPORT-032: Update vs Insert Logic**

- **Priority:** P1 (Should Have)
- **Description:** When overwriting, intelligently merge data
- **Acceptance Criteria:**
  - If imported note has newer `modified_at` timestamp, overwrite content
  - If existing note is newer, prompt user
  - Option to merge tags (union of both sets)
  - Preserve existing folder/collection memberships unless user specifies otherwise
- **Rationale:** Supports sync-like behavior for future cloud integration

### 3.5 Import Validation

**REQ-IMPORT-040: Pre-Import Validation**

- **Priority:** P0 (Must Have)
- **Description:** Validate files before attempting import
- **Acceptance Criteria:**
  - Check file encoding (prefer UTF-8, warn on others)
  - Check file size (warn if > 10MB)
  - Parse JSON/YAML structure before inserting to DB
  - Display validation errors in UI before import
- **Rationale:** Catch problems early, prevent partial imports

**REQ-IMPORT-041: Content Sanitization**

- **Priority:** P1 (Should Have)
- **Description:** Sanitize imported content for safety
- **Acceptance Criteria:**
  - Trim leading/trailing whitespace
  - Normalize line endings (CRLF → LF)
  - Validate UTF-8 encoding (replace invalid sequences)
  - Limit note content to 1MB (database efficiency)
- **Rationale:** Prevent database corruption and performance issues

**REQ-IMPORT-042: Metadata Validation**

- **Priority:** P1 (Should Have)
- **Description:** Validate metadata fields during import
- **Acceptance Criteria:**
  - Timestamps: Must be valid Unix epoch or ISO 8601
  - Tags: Array of strings, max 50 tags per note
  - Track UUID: Validate format (UUID v4), warn if track not found
  - Time ranges: Start < End, non-negative values
- **Rationale:** Maintain database integrity

### 3.6 Import Error Handling

**REQ-IMPORT-050: Graceful Failure Handling**

- **Priority:** P0 (Must Have)
- **Description:** Handle import errors without corrupting database
- **Acceptance Criteria:**
  - File not found: Show error, don't crash
  - Malformed JSON: Show error, skip file
  - Invalid YAML frontmatter: Log warning, import content only
  - Database constraint violation: Roll back transaction, show error
  - Batch import: Continue on individual failures, report at end
- **Rationale:** Robustness and user trust

**REQ-IMPORT-051: Import Rollback**

- **Priority:** P1 (Should Have)
- **Description:** Allow user to undo batch import if something goes wrong
- **Acceptance Criteria:**
  - Track all imported note IDs during batch operation
  - "Undo Import" button visible for 30 seconds after import completes
  - Undo deletes all imported notes in single transaction
- **Rationale:** Safety net for accidental bulk imports

**REQ-IMPORT-052: Import Log**

- **Priority:** P2 (Nice to Have)
- **Description:** Generate detailed log of import operation
- **Acceptance Criteria:**
  - Log file saved to user-accessible location
  - Contains: timestamp, files processed, successes/failures, errors
  - User can view log from "Recent Imports" section in Manager
- **Rationale:** Debugging and audit trail

---

## 4. Non-Functional Requirements

### 4.1 Performance

**REQ-IMPORT-EXPORT-NFR-001: Export Performance**

- **Priority:** P0 (Must Have)
- **Requirement:** Export 100 notes in < 1 second (Markdown or JSON)
- **Measurement:** Profiling during Phase 7 testing
- **Rationale:** Responsiveness for batch operations

**REQ-IMPORT-EXPORT-NFR-002: Import Performance**

- **Priority:** P0 (Must Have)
- **Requirement:** Import 100 notes in < 2 seconds (includes validation)
- **Measurement:** Profiling during Phase 7 testing
- **Rationale:** Acceptable for restore operations

**REQ-IMPORT-EXPORT-NFR-003: Memory Usage**

- **Priority:** P1 (Should Have)
- **Requirement:** Peak memory usage < 100MB during batch import/export (1000 notes)
- **Measurement:** Profiling with Valgrind/Instruments
- **Rationale:** Avoid swapping/crashes on memory-constrained systems

**REQ-IMPORT-EXPORT-NFR-004: Streaming for Large Operations**

- **Priority:** P2 (Nice to Have)
- **Requirement:** For > 1000 notes, use streaming I/O (don't load all in memory)
- **Implementation:** Write notes to disk incrementally during export
- **Rationale:** Scalability for power users

### 4.2 Reliability

**REQ-IMPORT-EXPORT-NFR-010: Transaction Safety**

- **Priority:** P0 (Must Have)
- **Requirement:** Batch imports are transactional (all-or-nothing or explicitly partial)
- **Acceptance Criteria:**
  - Use SQLite transactions for multi-note imports
  - If user cancels mid-import, rollback all changes
  - If error occurs, offer to rollback or commit partial import
- **Rationale:** Data integrity

**REQ-IMPORT-EXPORT-NFR-011: Filesystem Safety**

- **Priority:** P0 (Must Have)
- **Requirement:** Export operations never overwrite files without confirmation
- **Acceptance Criteria:**
  - Check for existing files before writing
  - Prompt user: Overwrite / Skip / Rename
  - Write to temp file first, then rename (atomic operation)
- **Rationale:** Prevent accidental data loss

**REQ-IMPORT-EXPORT-NFR-012: Encoding Consistency**

- **Priority:** P0 (Must Have)
- **Requirement:** All exports use UTF-8 encoding, imports auto-detect encoding
- **Acceptance Criteria:**
  - Markdown/JSON files explicitly specify UTF-8
  - Import detects UTF-8, UTF-16, UTF-16LE, UTF-16BE, ISO-8859-1
  - Unsupported encodings show error
- **Rationale:** Cross-platform compatibility

### 4.3 Usability

**REQ-IMPORT-EXPORT-NFR-020: Progress Feedback**

- **Priority:** P1 (Should Have)
- **Requirement:** Operations > 1 second show progress indicator
- **Acceptance Criteria:**
  - Progress bar for batch import/export
  - Shows: X of Y notes processed
  - Cancelable mid-operation (graceful abort)
- **Rationale:** User awareness and control

**REQ-IMPORT-EXPORT-NFR-021: Error Messages**

- **Priority:** P0 (Must Have)
- **Requirement:** Error messages are user-friendly and actionable
- **Acceptance Criteria:**
  - No raw exception messages shown to user
  - Errors include: What failed, why, how to fix
  - Example: "Could not export note 'My Note' because disk is full. Free up 50MB and try again."
- **Rationale:** Reduces user frustration

---

## 5. Data Schemas

### 5.1 JSON Export Schema

```json
{
  "$schema": "https://yourplugin.com/schemas/note-export-v1.json",
  "version": "1.0",
  "exported_at": "2025-10-07T14:30:00Z",
  "plugin_version": "1.0.0",
  "notes": [
    {
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "author_uuid": "123e4567-e89b-12d3-a456-426614174000",
      "project_uuid": "789e0123-e45b-67cd-a890-123456789abc",
      "project_name": "My Song v3",

      "content": "Remember to add more reverb to the vocal in the chorus.",
      "content_markdown": "Remember to add more reverb to the vocal in the chorus.\n\n@FabFilter Pro-R on Lead Vocals",

      "created_at": 1696723200,
      "created_at_iso": "2025-10-07T14:30:00Z",
      "modified_at": 1696727100,
      "modified_at_iso": "2025-10-07T15:45:00Z",

      "time_start_seconds": 45.5,
      "time_end_seconds": 78.2,
      "bar_start": 12,
      "beat_start": 1.0,
      "bar_end": 20,
      "beat_end": 3.0,
      "tempo_at_creation": 120.0,

      "track_uuid": "aaa111bb-2222-3333-4444-555555666666",
      "track_name": "Lead Vocals",
      "track_position": 3,
      "track_resolution_status": 0,

      "tags": ["mixing", "vocal", "reference"],
      "color": "#FF5733",

      "mentions": [
        {
          "type": "plugin",
          "plugin_name": "FabFilter Pro-R",
          "track_name": "Lead Vocals",
          "char_offset": 65,
          "char_length": 31
        }
      ],

      "folders": ["Project Notes", "Mixing"],
      "collections": ["Vocal Processing Tips"]
    }
  ]
}
```

**Schema Versioning:**

- V1: Current schema (above)
- Future versions must be backward-compatible OR include migration logic

### 5.2 Markdown Export Format

```markdown
---
uuid: 550e8400-e29b-41d4-a716-446655440000
created: 2025-10-07T14:30:00Z
modified: 2025-10-07T15:45:00Z
project: My Song v3
track: Lead Vocals
time_range: 45.5s - 78.2s
bar_range: 12.1 - 20.3
tags: [mixing, vocal, reference]
color: "#FF5733"
folders: [Project Notes, Mixing]
collections: [Vocal Processing Tips]
---

# Vocal Reverb Note

Remember to add more reverb to the vocal in the chorus.

@FabFilter Pro-R on Lead Vocals

---

### References
- Plugin: FabFilter Pro-R on Lead Vocals
```

### 5.3 Plain Text Import Format

Plain text files have no structure - entire contents become note content. User assigns project, folder, tags via import dialog.

---

## 6. Testing Requirements

### 6.1 Unit Tests

**REQ-TEST-EXPORT-001: Export Engine Tests**

- Export single note (Markdown, JSON)
- Export multiple notes (batch operations)
- Export with/without metadata
- Export with special characters in content (unicode, emojis)
- Export with long filenames (truncation)
- Export with empty notes (edge case)

**REQ-TEST-EXPORT-002: Filename Sanitization Tests**

- Test all invalid characters (`/\:*?"<>|`)
- Test long filenames (> 255 chars)
- Test unicode filenames (emoji, CJK characters)
- Test duplicate filename resolution

**REQ-TEST-EXPORT-003: Frontmatter Generation Tests**

- Validate YAML syntax
- Test all metadata fields
- Test optional fields (missing track, time range, etc.)
- Test escaping special characters in YAML values

**REQ-TEST-IMPORT-001: Import Engine Tests**

- Import valid Markdown (with frontmatter)
- Import Markdown without frontmatter
- Import plain text
- Import valid JSON
- Import malformed JSON (expect graceful failure)
- Import malformed YAML frontmatter

**REQ-TEST-IMPORT-002: UUID Conflict Tests**

- Import note with existing UUID (test skip/overwrite/create-new)
- Batch import with multiple conflicts
- Verify database state after each resolution strategy

**REQ-TEST-IMPORT-003: Validation Tests**

- Invalid timestamps (too large, negative, non-numeric)
- Invalid UUIDs (malformed strings)
- Invalid tags (not an array, non-string elements)
- Excessively large files (> 10MB)

### 6.2 Integration Tests

**REQ-TEST-ROUNDTRIP-001: Export-Import Roundtrip**

- **Critical Test:** Export note → Import → Verify identical data
- Test all metadata fields preserved
- Test mentions preserved
- Test folder/collection associations preserved
- Test with all supported formats (Markdown, JSON)

**REQ-TEST-ROUNDTRIP-002: Cross-Platform Roundtrip**

- Export on macOS → Import on Windows (verify)
- Export on Windows → Import on Linux (verify)
- Test filesystem encoding differences (HFS+ vs NTFS vs ext4)

### 6.3 Performance Tests

**REQ-TEST-PERF-001: Scalability Tests**

- Export 10 / 100 / 1000 / 10000 notes
- Import 10 / 100 / 1000 / 10000 notes
- Measure time and memory usage
- Verify no memory leaks (Valgrind/Instruments)

**REQ-TEST-PERF-002: Large Note Tests**

- Export note with 1MB content (max allowed size)
- Import note with 1MB content
- Verify no performance degradation

---

## 7. UI/UX Specifications

### 7.1 Export Dialog (Manager Window)

**Layout:**

```
┌─────────────────────────────────────────────────────┐
│              Export Notes                            │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Export Format:  ◉ Markdown  ○ JSON                │
│                                                      │
│  Options:                                           │
│  ☑ Include metadata (timestamps, tags, etc.)       │
│  ☑ Include @mentions as references                 │
│  ☑ Preserve folder structure                       │
│                                                      │
│  Filename Format:  [UUID ▼]                        │
│                                                      │
│  Destination:  [/Users/you/exports/  ] [Browse...] │
│                                                      │
│  [5 notes selected]                                 │
│                                                      │
│  [ Cancel ]                          [ Export ]     │
└─────────────────────────────────────────────────────┘
```

**Behavior:**

- Opens on: Right-click notes → "Export Selected..." OR toolbar "Export" button
- "Export" button disabled until destination selected
- Remember last used settings

### 7.2 Import Dialog (Manager Window)

**Layout:**

```
┌─────────────────────────────────────────────────────┐
│              Import Notes                            │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Source:  [Select Files...]  [Select Folder...]    │
│  Selected: 3 files                                   │
│                                                      │
│  Import To:                                         │
│  Project:  [Current Project (My Song v3) ▼]        │
│  Folder:   [None (root) ▼]                         │
│  Tags:     [imported, 2025-10-07      ]             │
│                                                      │
│  Options:                                           │
│  ◉ Preserve metadata from files                     │
│  ○ Generate new metadata                            │
│                                                      │
│  If UUID conflict:  [Prompt me ▼]                  │
│                                                      │
│  [ Cancel ]                          [ Import ]     │
└─────────────────────────────────────────────────────┘
```

**Behavior:**

- Opens on: Toolbar "Import" button OR drag-and-drop files
- "Import" button disabled until files selected
- UUID conflict dropdown: "Prompt me" / "Always skip" / "Always overwrite" / "Always create new"

### 7.3 UUID Conflict Dialog

**Layout:**

```
┌───────────────────────────────────────────────────┐
│           UUID Conflict                            │
├───────────────────────────────────────────────────┤
│                                                    │
│  A note with this UUID already exists:            │
│                                                    │
│  Existing Note:                                   │
│  "Vocal mixing tips"                              │
│  Modified: 2025-10-05 14:30                       │
│                                                    │
│  Imported Note:                                   │
│  "Vocal mixing tips"                              │
│  Modified: 2025-10-07 15:45  (newer)              │
│                                                    │
│  How would you like to proceed?                   │
│  ◉ Overwrite existing note with imported version  │
│  ○ Skip this note (keep existing)                 │
│  ○ Create new note (generate new UUID)            │
│                                                    │
│  ☐ Apply to all remaining conflicts               │
│                                                    │
│  [ Cancel Import ]           [ Continue ]         │
└───────────────────────────────────────────────────┘
```

---

## 8. Implementation Notes

### 8.1 C++ Best Practices

**File I/O:**

```cpp
// Use RAII for automatic file closing
std::ofstream file(path);
if (!file.is_open()) {
    return Err("Failed to open file for writing");
}
file << content;
// File automatically closed when scope ends
```

**Error Handling:**

```cpp
// Use Result<T> pattern
Result<void> exportNote(const Note& note, const std::filesystem::path& path) {
    // Attempt export
    if (/* error condition */) {
        return Err("Descriptive error message");
    }
    return Ok();
}

// Usage
auto result = exportNote(note, path);
if (result.isErr()) {
    showErrorToUser(result.error());
}
```

**UTF-8 Handling:**

```cpp
// Always use UTF-8 streams
#include <fstream>
#include <codecvt>

std::wstring_convert<std::codecvt_utf8<char32_t>, char32_t> converter;
std::string utf8_content = converter.to_bytes(wide_string);
```

**JSON Usage:**

```cpp
#include <nlohmann/json.hpp>

// Serialization
nlohmann::json j;
j["uuid"] = note.uuid;
j["content"] = note.content;
j["tags"] = nlohmann::json::array(note.tags);

std::ofstream file(path);
file << j.dump(2);  // Pretty-print with 2-space indent
```

**YAML Frontmatter:**

```cpp
// Simple approach: Manual generation (no library needed)
std::stringstream ss;
ss << "---\n";
ss << "uuid: " << note.uuid << "\n";
ss << "created: " << formatTimestamp(note.created_at) << "\n";
ss << "tags: [" << joinTags(note.tags) << "]\n";
ss << "---\n\n";
ss << note.content;

// For parsing imports, consider yaml-cpp library for robustness
```

### 8.2 Testing Strategy

**Manual Testing Checklist (Before V1 Release):**

- [ ] Export 1 note (Markdown, JSON)
- [ ] Export 100 notes (both formats)
- [ ] Import exported notes back (verify roundtrip)
- [ ] Import from external Markdown files (no frontmatter)
- [ ] Test UUID conflict resolution (all 3 options)
- [ ] Test batch import with folder structure
- [ ] Test with unicode filenames and content
- [ ] Test export to external drive (USB, network share)
- [ ] Test on all platforms (macOS, Windows, Linux)

### 8.3 Common Pitfalls

**Filesystem Issues:**

- Windows path length limit (260 chars) - use long path APIs
- Case-sensitive vs case-insensitive filesystems (macOS: both, Linux: sensitive, Windows: insensitive)
- Network drives may have different permissions

**Encoding Issues:**

- Always specify UTF-8 encoding explicitly
- Test with emojis, CJK characters, accented characters
- Windows Notepad creates UTF-8 with BOM - strip BOM on import

**Performance:**

- Don't load all notes into memory for batch export
- Use streaming writes: open file, write note, close, repeat
- For JSON array export, write opening `[`, then notes, then `]`

---

## 9. Acceptance Criteria

### 9.1 V1 Success Criteria

**Must Have (P0):**

- ✅ Export single note (Markdown, JSON)
- ✅ Export multiple selected notes
- ✅ Import single note (Markdown, plain text, JSON)
- ✅ Import multiple notes (batch)
- ✅ UUID conflict resolution (skip/overwrite/create-new)
- ✅ Metadata preservation in frontmatter (Markdown) and JSON
- ✅ Export/Import < 2 seconds for 100 notes
- ✅ Roundtrip test passes (export → import → identical data)

**Should Have (P1):**

- ✅ Folder structure preservation in exports
- ✅ @Mention expansion in exports
- ✅ Progress indicators for batch operations
- ✅ Project/folder assignment during import
- ✅ Export/Import presets

**Nice to Have (P2):**

- ✅ Drag-and-drop import
- ✅ Export manifest file
- ✅ Import undo (30-second window)
- ✅ Import log file

### 9.2 V2 Enhancements

- PDF export (with formatting)
- HTML export (with CSS styling)
- CSV export (for spreadsheet analysis)
- Import from Notion, Evernote, Apple Notes
- Automatic scheduled exports (daily backup)
- Cloud storage integration (export directly to Google Drive, Dropbox)
- Export templates (custom formatting)
- Diff view for UUID conflicts (show differences side-by-side)

---

## 10. Open Questions

1. **Should exports include attachments (future feature)?**
   - If yes, how to structure? Separate subfolder? Embed as base64?
   - **Defer to V2:** Attachments not in V1 scope

2. **Should we support exporting to cloud storage directly?**
   - Or require user to export locally, then upload manually?
   - **Decision:** Manual upload for V1, direct export in V2

3. **What's the ideal default filename format?**
   - Project-scoped (e.g., "MySong_Vocal_reverb_idea.md") - human-friendly
   - UUID (unique but not human-readable) - available as option
   - **Decision:** Project-scoped default with UUID as configurable alternative

4. **Should import auto-detect format by extension or content?**
   - Extension: Simple, fast
   - Content: Robust, handles renamed files
   - **Decision:** Extension-based for V1, content detection in V2

---

## 11. Document Revision History

| Version | Date       | Author | Changes                          |
|---------|------------|--------|----------------------------------|
| 1.0     | 2025-10-07 | Team   | Initial requirements document    |

---

## 12. Appendix: Example Files

### A1. Example Markdown Export (Minimal)

```markdown
---
uuid: 550e8400-e29b-41d4-a716-446655440000
created: 2025-10-07T14:30:00Z
modified: 2025-10-07T15:45:00Z
---

This is a simple note with minimal metadata.
```

### A2. Example JSON Export (Full)

See section 5.1 for complete schema

### A3. Example Import Scenarios

**Scenario 1: Import external Markdown (no frontmatter)**

- User writes note in VS Code
- File has no YAML frontmatter
- On import: Plugin generates UUID, uses current timestamp, assigns to selected project

**Scenario 2: Re-import exported note (UUID exists)**

- User exported notes for backup
- Modified note externally
- On re-import: UUID conflict detected
- User chooses "Overwrite" → note updated with external changes

**Scenario 3: Batch import from folder**

- User has 50 Markdown files in `/exported_notes/`
- Select folder in import dialog
- Plugin recursively finds all `.md` files
- Progress bar shows: "Importing 32 of 50..."
- Summary: "48 imported successfully, 2 failed (see log)"

---

**Next Steps:**

1. Review and approve requirements
2. Implement export engine (Markdown, JSON)
3. Implement import engine with validation
4. Create UI dialogs in Manager window
5. Write comprehensive tests (roundtrip critical)
6. Test on all platforms with various file types
