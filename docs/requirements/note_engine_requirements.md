# Note Engine - Requirements Document

**Component:** Note CRUD & Query Engine
**Version:** 1.0 (V1 - Notes Only)
**Last Updated:** 2025-10-07
**Owner:** Core Engine Team
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

The Note Engine is the core data access layer for notes. It provides Create, Read, Update, Delete (CRUD) operations, complex querying, search, and relationships with other entities (tags, folders, collections, tracks, time ranges). This is the foundation that all other components (HUD, Manager, Import/Export) build upon.

### 1.2 Scope

- **In Scope (V1):**
  - Note CRUD operations (create, read, update, delete)
  - Note querying and filtering (by project, time range, track, tags, folders, collections)
  - Full-text search across note content
  - Note associations (tags, folders, collections, mentions)
  - Time range management (absolute time ↔ bar/beat conversion)
  - Track resolution (UUID → track info, position fallback, unresolved handling)
  - Note versioning (modified_at tracking, no full history)
  - Validation and constraints
  - Performance optimization (indices, caching, query optimization)

- **Out of Scope (V1):**
  - Tasks, kanban views, task status (V2)
  - Note history/versioning (full undo/redo beyond modified_at)
  - Collaborative editing, real-time sync (V3)
  - AI-powered features (summarization, auto-tagging)
  - Note templates or snippets (V2)

### 1.3 Dependencies

- SQLite database (data storage)
- DAW Parser (project metadata, track info)
- Tagging System (tag associations)
- Time Converter (seconds ↔ bar/beat)
- UUID Manager (user and note UUIDs)

---

## 2. Functional Requirements - CRUD Operations

### 2.1 Create Note

**REQ-NOTE-001: Create Note**

- **Priority:** P0 (Must Have)
- **Description:** Create a new note with content and metadata
- **Acceptance Criteria:**
  - Generate unique UUID for note
  - Accept plain text content (required, 1-1MB)
  - Accept markdown content (optional, 1-1MB)
  - Auto-set created_at and modified_at timestamps
  - Associate with author_uuid (from UUID Manager)
  - Associate with project_uuid (required)
  - Optional: time range (start/end seconds, bar/beat)
  - Optional: track association (track_uuid, track_name, track_position)
  - Optional: tags (array of tag names)
  - Optional: color (hex code)
  - Return created note with database ID
- **Rationale:** Core functionality for note creation
- **Usage:**

```cpp
NoteCreateParams params;
params.content = "Add more reverb to vocal";
params.project_uuid = current_project.uuid;
params.time_start_seconds = 45.5;
params.time_end_seconds = 78.2;
params.track_uuid = vocal_track.uuid;
params.tags = {"mixing", "vocal", "reverb"};

auto result = note_engine.createNote(params);
if (result.isOk()) {
    Note created_note = result.value();
    // created_note.id is database ID
    // created_note.uuid is unique UUID
}
```

**REQ-NOTE-002: Create Note with Time Range**

- **Priority:** P0 (Must Have)
- **Description:** Create note with both absolute time and musical time
- **Acceptance Criteria:**
  - Accept time_start_seconds and time_end_seconds (absolute)
  - OR accept bar_start, beat_start, bar_end, beat_end (musical)
  - If musical time provided, convert to absolute using current tempo
  - If absolute time provided, convert to musical using current tempo
  - Store both representations in database
  - Store tempo_at_creation for recalculation if tempo changes
  - Validate: start < end, non-negative values
- **Rationale:** Notes must work with both time representations
- **Usage:**

```cpp
// Option 1: Absolute time
params.time_start_seconds = 45.5;
params.time_end_seconds = 78.2;
// Engine calculates bar/beat from tempo

// Option 2: Musical time
params.bar_start = 12;
params.beat_start = 1.0;
params.bar_end = 20;
params.beat_end = 3.0;
params.tempo_at_creation = 120.0;
// Engine calculates seconds from tempo
```

**REQ-NOTE-003: Create Global Note (No Time/Track Scope)**

- **Priority:** P0 (Must Have)
- **Description:** Create project-wide note not scoped to time or track
- **Acceptance Criteria:**
  - All time and track fields are optional (can be null)
  - Global notes appear in all contexts (HUD always shows them)
  - Useful for project-level notes: "Mastering reference", "Client feedback"
- **Rationale:** Not all notes are time/track specific

### 2.2 Read Note

**REQ-NOTE-010: Get Note by ID**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve a single note by database ID
- **Acceptance Criteria:**
  - Return Note object with all fields populated
  - Return error if note not found
  - Include associated data (tags, folders, collections, mentions)
  - Performance: < 5ms for single note retrieval
- **Usage:**

```cpp
auto result = note_engine.getNote(note_id);
if (result.isOk()) {
    Note note = result.value();
    // note.tags is populated
    // note.folders is populated
    // note.mentions is populated
}
```

**REQ-NOTE-011: Get Note by UUID**

- **Priority:** P1 (Should Have)
- **Description:** Retrieve note by UUID (useful for import/export)
- **Acceptance Criteria:**
  - Return Note object if UUID exists
  - Return error if not found
  - Performance: < 5ms (indexed on UUID)
- **Usage:**

```cpp
auto result = note_engine.getNoteByUUID("550e8400-...");
```

**REQ-NOTE-012: Get Notes for Project**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve all notes for a specific project
- **Acceptance Criteria:**
  - Accept project_uuid parameter
  - Return vector of notes sorted by created_at (newest first)
  - Optional: pagination (offset, limit)
  - Optional: include/exclude archived notes
  - Performance: < 50ms for 1000 notes
- **Usage:**

```cpp
auto notes = note_engine.getNotesForProject(project_uuid);
// Returns all notes for project

// With pagination
auto notes = note_engine.getNotesForProject(project_uuid,
    QueryOptions{.offset = 0, .limit = 50});
```

**REQ-NOTE-013: Get Notes by Time Range**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve notes visible at a specific time (for HUD)
- **Acceptance Criteria:**
  - Accept current_time_seconds and project_uuid
  - Return notes where:
    - time_start_seconds <= current_time <= time_end_seconds
    - OR time_start_seconds is NULL (global notes)
  - Optional: filter by track_uuid
  - Sorted by time_start_seconds ascending
  - Performance: < 10ms for 1000 notes with proper index
- **Usage:**

```cpp
// Get notes visible at playhead position
double current_time = 45.5;  // seconds
auto notes = note_engine.getNotesAtTime(project_uuid, current_time);
// Returns notes whose time range includes 45.5s
```

**REQ-NOTE-014: Get Notes by Track**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve all notes associated with a track
- **Acceptance Criteria:**
  - Accept track_uuid parameter
  - Return notes for that track only (not global notes)
  - Optional: filter by time range
  - Performance: < 20ms for 500 notes per track
- **Usage:**

```cpp
auto notes = note_engine.getNotesForTrack(track_uuid);
```

### 2.3 Update Note

**REQ-NOTE-020: Update Note Content**

- **Priority:** P0 (Must Have)
- **Description:** Update note content and/or metadata
- **Acceptance Criteria:**
  - Accept note_id and fields to update
  - Update modified_at timestamp automatically
  - Partial updates supported (only specified fields changed)
  - Validation: content length, time range validity
  - Return updated note
  - Performance: < 10ms
- **Usage:**

```cpp
NoteUpdateParams params;
params.note_id = note_id;
params.content = "Updated content";
params.tags = {"mixing", "vocal", "eq"};  // Replaces existing tags

auto result = note_engine.updateNote(params);
```

**REQ-NOTE-021: Update Note Time Range**

- **Priority:** P0 (Must Have)
- **Description:** Adjust note time range after creation
- **Acceptance Criteria:**
  - Can update absolute time (seconds)
  - Can update musical time (bars/beats)
  - Automatically recalculates complementary representation
  - Updates tempo_at_creation if tempo changed
  - Validation: start < end
- **Usage:**

```cpp
note_engine.updateNoteTimeRange(note_id,
    50.0,   // new start
    80.0);  // new end
```

**REQ-NOTE-022: Update Note Track Association**

- **Priority:** P1 (Should Have)
- **Description:** Reassign note to different track
- **Acceptance Criteria:**
  - Accept new track_uuid
  - Update track_name and track_position
  - Handle track resolution (verify track exists)
  - Can set to NULL (convert to global note)
- **Usage:**

```cpp
note_engine.updateNoteTrack(note_id, new_track_uuid);
```

### 2.4 Delete Note (Soft Delete)

**REQ-NOTE-030: Soft Delete Note**

- **Priority:** P0 (Must Have)
- **Description:** Mark note as deleted without removing from database
- **Acceptance Criteria:**
  - Set `is_deleted = 1` and `deleted_at = current_timestamp`
  - Note hidden from all queries by default
  - Associations (tags, folders, collections) remain intact
  - Can be restored within 30 days
  - Performance: < 5ms
- **Usage:**

```cpp
auto result = note_engine.deleteNote(note_id);
// Note marked as deleted, not removed from database
```

- **Rationale:** User safety, accidental deletion recovery

**REQ-NOTE-031: Restore Deleted Note**

- **Priority:** P0 (Must Have)
- **Description:** Restore a soft-deleted note
- **Acceptance Criteria:**
  - Set `is_deleted = 0` and clear `deleted_at`
  - Note becomes visible in queries again
  - All associations restored
  - Can only restore notes deleted < 30 days ago
- **Usage:**

```cpp
auto result = note_engine.restoreNote(note_id);
```

**REQ-NOTE-032: Permanently Delete Note**

- **Priority:** P1 (Should Have)
- **Description:** Hard delete note and all associations (admin action)
- **Acceptance Criteria:**
  - Only available from "Trash" view in Manager
  - Confirmation dialog required
  - Delete note from database permanently
  - Cascade delete: note_tags, note_folders, note_collections, mentions, attachments
  - Delete associated attachment files from filesystem
  - Cannot be undone
- **Usage:**

```cpp
auto result = note_engine.permanentlyDeleteNote(note_id);
// Note and all associations removed from database
// Attachment files deleted from disk
```

**REQ-NOTE-033: Get Deleted Notes (Trash View)**

- **Priority:** P1 (Should Have)
- **Description:** View all deleted notes (last 30 days)
- **Acceptance Criteria:**
  - Return notes where `is_deleted = 1`
  - Sorted by `deleted_at` DESC (most recently deleted first)
  - Show time remaining before auto-purge
  - Filter by project
- **Usage:**

```cpp
auto deleted_notes = note_engine.getDeletedNotes(project_uuid);
// Shows notes deleted in last 30 days
```

**REQ-NOTE-034: Auto-Purge Deleted Notes**

- **Priority:** P1 (Should Have)
- **Description:** Automatically permanently delete notes after 30 days
- **Acceptance Criteria:**
  - Background job runs daily
  - Finds notes where `is_deleted = 1` AND `deleted_at < now() - 30 days`
  - Permanently deletes these notes
  - Logs purge operation (how many notes deleted)
- **Usage:**

```cpp
// Called by background job
auto result = note_engine.purgeOldDeletedNotes();
// result.value() = number of notes purged
```

**REQ-NOTE-035: Bulk Delete Notes**

- **Priority:** P1 (Should Have)
- **Description:** Soft delete multiple notes in single transaction
- **Acceptance Criteria:**
  - Accept vector of note_ids
  - Soft delete in single transaction (all-or-nothing)
  - Return count of deleted notes
  - Performance: < 100ms for 100 notes
- **Usage:**

```cpp
std::vector<int> note_ids = {1, 2, 3, 4, 5};
auto result = note_engine.deleteNotes(note_ids);
// result.value() = 5 (deleted count)
```

---

## 3. Functional Requirements - Querying & Filtering

### 3.1 Complex Queries

**REQ-NOTE-040: Query Builder Pattern**

- **Priority:** P1 (Should Have)
- **Description:** Flexible query interface for complex filtering
- **Acceptance Criteria:**
  - Chainable query methods
  - Support multiple filters (AND logic)
  - Optional sorting and pagination
  - Performance: Queries optimized with proper indices
- **Usage:**

```cpp
auto notes = note_engine.query()
    .project(project_uuid)
    .tags({"mixing", "vocal"})  // AND logic
    .timeRange(45.0, 80.0)
    .track(track_uuid)
    .sortBy(SortField::CREATED_AT, SortOrder::DESC)
    .limit(50)
    .execute();
```

**REQ-NOTE-041: Filter by Tags (AND/OR Logic)**

- **Priority:** P0 (Must Have)
- **Description:** Filter notes by tag combinations
- **Acceptance Criteria:**
  - AND logic: notes with ALL specified tags
  - OR logic: notes with ANY specified tag
  - NOT logic: notes without specified tag
  - Performance: < 50ms for 1000 notes
- **Usage:**

```cpp
// AND: notes with both "mixing" AND "vocal"
auto notes = note_engine.getNotesWithTagsAND(
    project_uuid,
    {"mixing", "vocal"}
);

// OR: notes with "mixing" OR "vocal"
auto notes = note_engine.getNotesWithTagsOR(
    project_uuid,
    {"mixing", "vocal"}
);

// NOT: notes tagged "mixing" but NOT "completed"
auto notes = note_engine.query()
    .project(project_uuid)
    .tags({"mixing"})
    .excludeTags({"completed"})
    .execute();
```

**REQ-NOTE-042: Filter by Folder**

- **Priority:** P1 (Should Have)
- **Description:** Get notes in a specific folder (and optionally subfolders)
- **Acceptance Criteria:**
  - Accept folder_id
  - Optional: include notes in nested subfolders (recursive)
  - Performance: < 30ms for 500 notes
- **Usage:**

```cpp
auto notes = note_engine.getNotesInFolder(folder_id,
    QueryOptions{.recursive = true});
```

**REQ-NOTE-043: Filter by Collection**

- **Priority:** P1 (Should Have)
- **Description:** Get notes in a specific collection (cross-project)
- **Acceptance Criteria:**
  - Accept collection_id
  - Returns notes from all projects in collection
  - Performance: < 50ms for 500 notes
- **Usage:**

```cpp
auto notes = note_engine.getNotesInCollection(collection_id);
```

**REQ-NOTE-044: Filter Untagged Notes**

- **Priority:** P1 (Should Have)
- **Description:** Find notes without any tags
- **Acceptance Criteria:**
  - Returns notes with 0 tags
  - Useful for finding notes that need categorization
  - Performance: < 30ms for 1000 notes
- **Usage:**

```cpp
auto notes = note_engine.getUntaggedNotes(project_uuid);
```

### 3.2 Search

**REQ-NOTE-050: Full-Text Search**

- **Priority:** P0 (Must Have)
- **Description:** Search note content using keywords
- **Acceptance Criteria:**
  - Search in content and content_markdown fields
  - Case-insensitive
  - Substring matching: "reverb" matches "reverb", "Reverb", "add reverb to"
  - Multiple keywords: AND logic (all must appear)
  - Performance: < 100ms for 1000 notes
- **Usage:**

```cpp
auto notes = note_engine.searchNotes(project_uuid, "reverb compression");
// Returns notes containing both "reverb" AND "compression"
```

**REQ-NOTE-051: Search by Tag Syntax**

- **Priority:** P1 (Should Have)
- **Description:** Search using special tag syntax
- **Acceptance Criteria:**
  - Syntax: `#tag_name` to filter by tag
  - Can combine: `#mixing reverb` searches mixing-tagged notes for "reverb"
  - Multiple tags: `#mixing #vocal` (AND logic)
- **Usage:**

```cpp
auto notes = note_engine.searchNotes(project_uuid, "#mixing #vocal reverb");
// Returns notes tagged with "mixing" AND "vocal" AND containing "reverb"
```

**REQ-NOTE-052: Search by Mention Syntax**

- **Priority:** P2 (Nice to Have)
- **Description:** Search for notes mentioning specific tracks/plugins
- **Acceptance Criteria:**
  - Syntax: `@track_name` or `@plugin_name`
  - Searches mentions table (structured references)
  - Can combine with keywords: `@Serum reverb`
- **Usage:**

```cpp
auto notes = note_engine.searchNotes(project_uuid, "@FabFilter Pro-Q");
// Returns notes mentioning FabFilter Pro-Q plugin
```

**REQ-NOTE-053: Search Highlighting**

- **Priority:** P2 (Nice to Have)
- **Description:** Return search results with match positions
- **Acceptance Criteria:**
  - Return array of match positions (char offset, length)
  - UI can highlight search terms in content
  - Performance: No significant overhead
- **Usage:**

```cpp
auto results = note_engine.searchNotesWithHighlights(project_uuid, "reverb");
for (const auto& result : results) {
    Note note = result.note;
    std::vector<MatchPosition> matches = result.matches;
    // matches[0] = {char_offset: 25, char_length: 6}
}
```

### 3.3 Sorting & Pagination

**REQ-NOTE-060: Sort Notes**

- **Priority:** P0 (Must Have)
- **Description:** Sort notes by various fields
- **Acceptance Criteria:**
  - Sort fields: created_at, modified_at, time_start_seconds, title (first line)
  - Sort order: ascending or descending
  - Default: modified_at DESC (most recently modified first)
  - Performance: < 10ms additional overhead
- **Usage:**

```cpp
auto notes = note_engine.query()
    .project(project_uuid)
    .sortBy(SortField::CREATED_AT, SortOrder::ASC)
    .execute();
```

**REQ-NOTE-061: Pagination**

- **Priority:** P1 (Should Have)
- **Description:** Retrieve notes in pages for UI performance
- **Acceptance Criteria:**
  - Accept offset and limit parameters
  - Return subset of results
  - Provide total count (for "Showing X of Y" UI)
  - Performance: No full table scan (use LIMIT/OFFSET)
- **Usage:**

```cpp
QueryOptions options;
options.offset = 0;
options.limit = 50;
auto results = note_engine.getNotesForProject(project_uuid, options);
// results.notes has up to 50 notes
// results.total_count has total matching notes
```

---

## 4. Functional Requirements - Relationships & Associations

### 4.1 Tag Associations

**REQ-NOTE-070: Add Tags to Note**

- **Priority:** P0 (Must Have)
- **Description:** Associate one or more tags with a note
- **Acceptance Criteria:**
  - Handled by TagManager (already designed)
  - Note Engine provides convenience method
  - Updates note.modified_at
- **Usage:**

```cpp
note_engine.addTagsToNote(note_id, {"mixing", "vocal"});
```

**REQ-NOTE-071: Remove Tags from Note**

- **Priority:** P0 (Must Have)
- **Description:** Disassociate tags from note
- **Acceptance Criteria:**
  - Handled by TagManager
  - Updates note.modified_at
- **Usage:**

```cpp
note_engine.removeTagsFromNote(note_id, {"completed"});
```

**REQ-NOTE-072: Get Note Tags**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve all tags for a note
- **Acceptance Criteria:**
  - Return vector of Tag objects
  - Sorted alphabetically
  - Performance: < 5ms
- **Usage:**

```cpp
auto tags = note_engine.getNoteTags(note_id);
```

### 4.2 Folder Associations

**REQ-NOTE-080: Add Note to Folder**

- **Priority:** P1 (Should Have)
- **Description:** Place note in folder(s)
- **Acceptance Criteria:**
  - Note can be in multiple folders (many-to-many)
  - Insert into note_folders table
  - Updates note.modified_at
- **Usage:**

```cpp
note_engine.addNoteToFolder(note_id, folder_id);
```

**REQ-NOTE-081: Remove Note from Folder**

- **Priority:** P1 (Should Have)
- **Description:** Remove note from folder
- **Acceptance Criteria:**
  - Delete from note_folders table
  - Updates note.modified_at
- **Usage:**

```cpp
note_engine.removeNoteFromFolder(note_id, folder_id);
```

**REQ-NOTE-082: Get Note Folders**

- **Priority:** P1 (Should Have)
- **Description:** Retrieve all folders containing this note
- **Acceptance Criteria:**
  - Return vector of Folder objects
  - Performance: < 5ms
- **Usage:**

```cpp
auto folders = note_engine.getNoteFolders(note_id);
```

### 4.3 Collection Associations

**REQ-NOTE-090: Add Note to Collection**

- **Priority:** P1 (Should Have)
- **Description:** Add note to collection
- **Acceptance Criteria:**
  - Insert into note_collections table
  - Updates note.modified_at
- **Usage:**

```cpp
note_engine.addNoteToCollection(note_id, collection_id);
```

**REQ-NOTE-091: Get Note Collections**

- **Priority:** P1 (Should Have)
- **Description:** Retrieve all collections containing this note
- **Acceptance Criteria:**
  - Return vector of Collection objects
  - Performance: < 5ms
- **Usage:**

```cpp
auto collections = note_engine.getNoteCollections(note_id);
```

### 4.4 Mention Associations

**REQ-NOTE-100: Get Note Mentions**

- **Priority:** P1 (Should Have)
- **Description:** Retrieve all @mentions in a note
- **Acceptance Criteria:**
  - Return vector of Mention objects
  - Includes track and plugin mentions
  - Sorted by char_offset (order in content)
- **Usage:**

```cpp
auto mentions = note_engine.getNoteMentions(note_id);
```

**REQ-NOTE-101: Find Notes Mentioning Track/Plugin**

- **Priority:** P2 (Nice to Have)
- **Description:** Reverse lookup - find notes that mention X
- **Acceptance Criteria:**
  - Query by track_uuid or plugin name
  - Returns all notes containing that mention
  - Performance: < 30ms for 500 notes
- **Usage:**

```cpp
auto notes = note_engine.getNotesWithMention(
    MentionType::PLUGIN,
    "FabFilter Pro-Q"
);
```

---

## 5. Functional Requirements - Attachments

### 5.1 Attachment Management

**REQ-NOTE-110: Add Attachment to Note**

- **Priority:** P0 (Must Have)
- **Description:** Upload and associate files with notes
- **Acceptance Criteria:**
  - Supported file types: images (.jpg, .png, .gif, .webp), audio (.wav, .mp3, .m4a, .flac), documents (.pdf, .txt, .md)
  - Max file size per attachment: 50MB
  - Max total attachments per note: 20
  - Max total storage per user: 2GB (V1 local limit)
  - Files stored in user-specific directory: `~/Library/Application Support/YourPlugin/attachments/{user_uuid}/{note_uuid}/`
  - Filename sanitization (remove path separators, special chars)
  - Generate unique file ID (UUID) to prevent collisions
  - Store metadata in `attachments` table
  - Performance: Non-blocking upload (background thread)
- **Usage:**

```cpp
AttachmentParams params;
params.note_id = note_id;
params.file_path = "/Users/you/Desktop/vocal_reference.wav";
params.file_type = AttachmentType::AUDIO;

auto result = note_engine.addAttachment(params);
if (result.isOk()) {
    Attachment attachment = result.value();
    // attachment.file_path = internal storage path
    // attachment.file_size = size in bytes
}
```

**REQ-NOTE-111: Get Note Attachments**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve all attachments for a note
- **Acceptance Criteria:**
  - Return vector of Attachment objects
  - Sorted by created_at (oldest first)
  - Include metadata: filename, file_type, file_size, thumbnail (for images)
  - Performance: < 10ms
- **Usage:**

```cpp
auto attachments = note_engine.getNoteAttachments(note_id);
```

**REQ-NOTE-112: Download/Open Attachment**

- **Priority:** P0 (Must Have)
- **Description:** Retrieve attachment file for viewing/playback
- **Acceptance Criteria:**
  - Return file path for local access
  - Verify file exists before returning
  - Support streaming for large audio files
  - Open with system default application
- **Usage:**

```cpp
auto result = note_engine.getAttachmentPath(attachment_id);
if (result.isOk()) {
    std::filesystem::path file_path = result.value();
    // UI can open file or stream audio
}
```

**REQ-NOTE-113: Delete Attachment**

- **Priority:** P0 (Must Have)
- **Description:** Remove attachment from note and filesystem
- **Acceptance Criteria:**
  - Delete from `attachments` table
  - Delete file from filesystem
  - Update note's `modified_at` timestamp
  - Recalculate total storage used
  - Performance: < 20ms
- **Usage:**

```cpp
auto result = note_engine.deleteAttachment(attachment_id);
// File deleted from disk and database
```

### 5.2 Attachment Validation & Security

**REQ-NOTE-120: File Type Validation**

- **Priority:** P0 (Must Have)
- **Description:** Validate file types before accepting uploads
- **Acceptance Criteria:**
  - Check file extension (whitelist approach)
  - Check MIME type (read file header, don't trust extension)
  - Reject executable files (.exe, .sh, .bat, .app, .dmg)
  - Reject archive files (.zip, .tar, .gz) to prevent zip bombs
  - Clear error message for rejected files
- **Rationale:** Security, prevent malware uploads
- **Test Case:**

```cpp
ASSERT_TRUE(validateAttachment("image.jpg").isOk());
ASSERT_TRUE(validateAttachment("malware.exe").isErr());
ASSERT_TRUE(validateAttachment("suspicious.zip").isErr());
```

**REQ-NOTE-121: File Size Validation**

- **Priority:** P0 (Must Have)
- **Description:** Enforce file size limits
- **Acceptance Criteria:**
  - Per-file limit: 50MB
  - Per-note limit: 20 attachments
  - Per-user limit: 2GB total storage
  - Check available disk space before upload
  - Show progress bar for uploads > 10MB
  - Allow cancellation of in-progress uploads
- **Rationale:** Resource management, prevent abuse

**REQ-NOTE-122: Filename Sanitization**

- **Priority:** P0 (Must Have)
- **Description:** Sanitize attachment filenames before storage
- **Acceptance Criteria:**
  - Remove path separators: `/`, `\`
  - Remove dangerous characters: `:`, `*`, `?`, `"`, `<`, `>`, `|`
  - Limit length to 200 characters
  - Preserve file extension
  - Generate unique filename if collision: `file.jpg` → `file_001.jpg`
- **Rationale:** Filesystem security (same as export system)

### 5.3 Attachment Storage

**REQ-NOTE-130: Local File Storage**

- **Priority:** P0 (Must Have)
- **Description:** Store attachment files in organized directory structure
- **Acceptance Criteria:**
  - Base path: `~/Library/Application Support/YourPlugin/attachments/` (macOS)
  - Structure: `attachments/{user_uuid}/{note_uuid}/{attachment_uuid}_{filename}`
  - Example: `attachments/123e4567-.../550e8400-.../abc12345_vocal_reference.wav`
  - Create directories as needed (mkdir -p)
  - Permissions: User read/write only (0700)
- **Rationale:** Organized, secure storage

**REQ-NOTE-131: Storage Quota Management**

- **Priority:** P1 (Should Have)
- **Description:** Track and enforce storage limits
- **Acceptance Criteria:**
  - Calculate total storage used on plugin startup
  - Update storage count on add/delete attachment
  - Show storage usage in Manager: "1.2 GB / 2 GB used"
  - Block new attachments when limit reached
  - Offer to delete old attachments to free space
- **Usage:**

```cpp
auto usage = note_engine.getStorageUsage(user_uuid);
// usage.used_bytes = 1200000000 (1.2 GB)
// usage.limit_bytes = 2000000000 (2 GB)
// usage.percentage = 60.0
```

**REQ-NOTE-132: Orphaned File Cleanup**

- **Priority:** P2 (Nice to Have)
- **Description:** Detect and remove orphaned attachment files
- **Acceptance Criteria:**
  - Background job scans attachment directory
  - Finds files not in `attachments` table
  - Offers to delete orphaned files (UI prompt)
  - Useful after database corruption or manual file deletion
- **Usage:**

```cpp
auto orphans = note_engine.findOrphanedAttachments();
// Returns list of file paths not in database
```

### 5.4 Attachment Display

**REQ-NOTE-140: Image Thumbnails**

- **Priority:** P1 (Should Have)
- **Description:** Generate thumbnails for image attachments
- **Acceptance Criteria:**
  - Generate on upload (background thread)
  - Thumbnail size: 200x200px (maintain aspect ratio)
  - Store in `attachments/thumbnails/` subdirectory
  - Use platform image APIs (macOS: NSImage, Windows: WIC, Linux: ImageMagick)
  - Show thumbnail in note card/list
- **Rationale:** Visual scanning, performance (don't load full images)

**REQ-NOTE-141: Audio Waveform Preview**

- **Priority:** P2 (Nice to Have)
- **Description:** Generate waveform visualization for audio attachments
- **Acceptance Criteria:**
  - Generate on upload (background thread)
  - Waveform image: 400x100px
  - Store as PNG in `attachments/waveforms/` subdirectory
  - Show in note editor
- **Rationale:** Quick visual reference for audio notes

**REQ-NOTE-142: Inline Audio Playback**

- **Priority:** P0 (Must Have)
- **Description:** Play audio attachments directly in note editor
- **Acceptance Criteria:**
  - Embedded audio player with play/pause/seek controls
  - Show waveform if available, otherwise show progress bar
  - Display current time and total duration
  - Volume control
  - Keyboard shortcuts (spacebar = play/pause)
  - Support common formats: .wav, .mp3, .m4a, .flac
  - Use platform audio APIs (macOS: AVAudioPlayer, Windows: DirectSound, Linux: ALSA)
  - No external app required
- **Rationale:** Seamless workflow for audio production notes
- **Usage:** User uploads vocal reference → clicks play → listens while reading note

### 5.5 Attachment User Experience

**REQ-NOTE-150: Drag-and-Drop Upload**

- **Priority:** P0 (Must Have)
- **Description:** Drag files from OS file manager onto note to attach
- **Acceptance Criteria:**
  - Drop zone in note editor (entire note area accepts drops)
  - Visual feedback on drag-over (highlight border, show "Drop to attach")
  - Support multiple files in single drag operation
  - Show upload progress for each file
  - Validate files before upload (type, size)
  - Works in both HUD and Manager windows
- **Rationale:** Natural, fast workflow for attaching files
- **Usage:** User drags audio file from DAW mixer window onto note → auto-attached

**REQ-NOTE-151: Export with Attachments**

- **Priority:** P1 (Should Have)
- **Description:** Include attachments when exporting notes
- **Acceptance Criteria:**
  - Export creates `attachments/` subfolder
  - Copies attachment files to export directory
  - Markdown export includes attachment references: `![Image](attachments/image.jpg)`
  - JSON export includes file paths (relative)
  - Maintains folder structure for multiple notes
- **Usage:**

```
exported_notes/
├── note1.md
├── note2.md
└── attachments/
    ├── image1.jpg
    └── audio1.wav
```

**REQ-NOTE-151: Import with Attachments**

- **Priority:** P1 (Should Have)
- **Description:** Restore attachments when importing notes
- **Acceptance Criteria:**
  - Detect `attachments/` folder in import directory
  - Parse attachment references in markdown/JSON
  - Copy files to internal storage
  - Validate file types and sizes
  - Skip missing files with warning (don't fail entire import)
- **Rationale:** Complete backup/restore workflow

---

## 6. Functional Requirements - Time Range Management

### 5.1 Time Conversion

**REQ-NOTE-110: Convert Absolute to Musical Time**

- **Priority:** P0 (Must Have)
- **Description:** Convert seconds to bars/beats using tempo
- **Acceptance Criteria:**
  - Accept time_seconds, tempo_bpm, time_signature
  - Return bar and beat (fractional)
  - Handle edge cases: tempo = 0, negative time
- **Usage:**

```cpp
auto musical_time = time_converter.secondsToBarBeat(
    45.5,   // seconds
    120.0,  // BPM
    4, 4    // 4/4 time
);
// musical_time.bar = 9
// musical_time.beat = 1.5
```

**REQ-NOTE-111: Convert Musical to Absolute Time**

- **Priority:** P0 (Must Have)
- **Description:** Convert bars/beats to seconds using tempo
- **Acceptance Criteria:**
  - Accept bar, beat, tempo_bpm, time_signature
  - Return time_seconds
- **Usage:**

```cpp
double seconds = time_converter.barBeatToSeconds(
    9,      // bar
    1.5,    // beat
    120.0,  // BPM
    4       // beats per bar
);
// seconds = 45.5
```

### 5.2 Tempo Change Handling

**REQ-NOTE-120: Recalculate Time on Tempo Change**

- **Priority:** P1 (Should Have)
- **Description:** When project tempo changes, recalculate note time ranges
- **Acceptance Criteria:**
  - Bar/beat positions stay constant (they "stick" to musical time)
  - Absolute time (seconds) recalculated based on new tempo
  - Updates tempo_at_creation field
  - Batch operation for all notes in project
- **Usage:**

```cpp
// Project tempo changed from 120 to 140 BPM
note_engine.recalculateTimeRanges(project_uuid, 140.0);
// All notes in project updated
```

---

## 6. Functional Requirements - Track Resolution

### 6.1 Track Matching

**REQ-NOTE-130: Resolve Track UUID**

- **Priority:** P0 (Must Have)
- **Description:** Match note track_uuid to current project tracks
- **Acceptance Criteria:**
  - Strategy 1: Try UUID match (best case)
  - Strategy 2: Fall back to position match (with warning)
  - Strategy 3: Mark as unresolved (user must manually re-link)
  - Set track_resolution_status field
- **Usage:**

```cpp
auto status = note_engine.resolveNoteTrack(note_id, current_tracks);
// status = TrackResolutionStatus::RESOLVED (0)
//        | TrackResolutionStatus::WARNING (1)
//        | TrackResolutionStatus::UNRESOLVED (2)
```

**REQ-NOTE-131: Bulk Track Resolution**

- **Priority:** P1 (Should Have)
- **Description:** Resolve tracks for all notes in project
- **Acceptance Criteria:**
  - Called after DAW project re-parsing
  - Updates all notes in single transaction
  - Returns count of resolved/warning/unresolved
  - Performance: < 200ms for 500 notes
- **Usage:**

```cpp
auto result = note_engine.resolveAllTracks(project_uuid, current_tracks);
// result.resolved = 450
// result.warning = 30
// result.unresolved = 20
```

**REQ-NOTE-132: Get Unresolved Notes**

- **Priority:** P1 (Should Have)
- **Description:** Find notes with track resolution issues
- **Acceptance Criteria:**
  - Filter by track_resolution_status = UNRESOLVED
  - Useful for prompting user to fix broken references
- **Usage:**

```cpp
auto notes = note_engine.getUnresolvedNotes(project_uuid);
// Returns notes with broken track references
```

---

## 7. Non-Functional Requirements

### 7.1 Performance

**REQ-NOTE-NFR-001: Query Performance**

- **Priority:** P0 (Must Have)
- **Requirement:** All queries complete in < 100ms for 1000 notes
- **Measurement:** Profiling with realistic datasets
- **Rationale:** Smooth UI experience

**REQ-NOTE-NFR-002: Create/Update Performance**

- **Priority:** P0 (Must Have)
- **Requirement:** CRUD operations complete in < 10ms
- **Measurement:** Profiling during testing
- **Rationale:** Must not block UI

**REQ-NOTE-NFR-003: Search Performance**

- **Priority:** P1 (Should Have)
- **Requirement:** Full-text search completes in < 200ms for 1000 notes
- **Measurement:** Profiling with various search terms
- **Rationale:** Acceptable for user-initiated search

**REQ-NOTE-NFR-004: Bulk Operation Performance**

- **Priority:** P1 (Should Have)
- **Requirement:** Bulk delete/update of 100 notes completes in < 500ms
- **Measurement:** Profiling with batch operations
- **Rationale:** Acceptable for infrequent bulk operations

### 7.2 Scalability

**REQ-NOTE-NFR-010: Maximum Notes per Project**

- **Priority:** P1 (Should Have)
- **Requirement:** System supports up to 10,000 notes per project
- **Acceptance Criteria:**
  - Queries remain performant with 10,000 notes
  - UI doesn't freeze when loading large projects
  - Pagination used in Manager window
- **Rationale:** Power users over years of production

**REQ-NOTE-NFR-011: Maximum Content Size**

- **Priority:** P0 (Must Have)
- **Requirement:** Note content limited to 1MB
- **Acceptance Criteria:**
  - Validation on create/update
  - User-friendly error message
  - UI shows character count as approaching limit
- **Rationale:** Database efficiency, prevent abuse

### 7.3 Reliability

**REQ-NOTE-NFR-020: Data Integrity**

- **Priority:** P0 (Must Have)
- **Requirement:** Foreign key constraints prevent orphaned data
- **Acceptance Criteria:**
  - CASCADE DELETE for note associations
  - Cannot create note without valid project_uuid
  - Cannot reference non-existent tags/folders/collections
- **Rationale:** Database consistency

**REQ-NOTE-NFR-021: Transaction Safety**

- **Priority:** P0 (Must Have)
- **Requirement:** Bulk operations are atomic
- **Acceptance Criteria:**
  - Use SQLite transactions for bulk create/update/delete
  - All succeed or all fail (no partial operations)
- **Rationale:** Data consistency

---

## 8. Security Requirements

### 8.1 Input Validation

**REQ-NOTE-SEC-001: Content Validation**

- **Priority:** P0 (Must Have)
- **Description:** Validate note content before storage
- **Acceptance Criteria:**
  - Content length: 1 character to 1MB
  - Accept UTF-8 encoding only
  - Trim leading/trailing whitespace (optional)
  - No executable content validation (users can write scripts in notes)
- **Rationale:** Database integrity
- **Test Case:**

```cpp
ASSERT_TRUE(note_engine.createNote("").isErr());  // Too short
ASSERT_TRUE(note_engine.createNote(std::string(1MB+1, 'x')).isErr());  // Too long
```

**REQ-NOTE-SEC-002: SQL Injection Prevention**

- **Priority:** P0 (Must Have)
- **Description:** All queries use parameterized statements
- **Acceptance Criteria:**
  - No string concatenation for SQL
  - Use `?` placeholders for user input
  - Test with malicious content: `'; DROP TABLE notes; --`
- **Rationale:** Database security
- **Test Case:**

```cpp
std::string malicious = "'; DROP TABLE notes; --";
auto result = note_engine.createNote(NoteCreateParams{.content = malicious});
ASSERT_TRUE(result.isOk());
ASSERT_TRUE(database.tableExists("notes"));  // Table still exists
```

### 8.2 Authorization (Future: V3)

**REQ-NOTE-SEC-010: Note Ownership (V3 Preview)**

- **Priority:** P2 (V3 Feature)
- **Description:** Prepare for multi-user scenarios
- **Acceptance Criteria:**
  - author_uuid field already exists
  - In V3: Check author_uuid matches current user before update/delete
  - V1: No authorization checks (single user)
- **Rationale:** Foundation for V3 sharing

---

## 9. Data Model

### 9.1 Note Structure (Already Defined in Architecture Doc)

```cpp
struct Note {
    int id;                                      // Database ID
    std::string uuid;                            // Unique UUID
    std::string author_uuid;                     // User who created note
    std::string project_uuid;                    // Which project

    std::string content;                         // Plain text content
    std::string content_markdown;                // Markdown content (optional)

    std::optional<double> time_start_seconds;    // Absolute time range
    std::optional<double> time_end_seconds;
    std::optional<int> bar_start;                // Musical time range
    std::optional<double> beat_start;
    std::optional<int> bar_end;
    std::optional<double> beat_end;
    std::optional<double> tempo_at_creation;

    std::optional<std::string> track_uuid;       // Track association
    std::string track_name;                      // For display/fallback
    std::optional<int> track_position;
    int track_resolution_status;                 // 0=resolved, 1=warning, 2=unresolved

    std::string tags_json;                       // JSON array of tag strings
    std::optional<std::string> color;            // Hex color

    int64_t created_at;                          // Unix timestamp
    int64_t modified_at;                         // Unix timestamp

    bool is_deleted;                             // Soft delete flag
    std::optional<int64_t> deleted_at;           // When deleted (if is_deleted=true)

    // Populated by joins (not in database)
    std::vector<Tag> tags;
    std::vector<Folder> folders;
    std::vector<Collection> collections;
    std::vector<Mention> mentions;
    std::vector<Attachment> attachments;
};

struct Attachment {
    int id;
    int note_id;
    std::string uuid;                            // Unique file UUID
    std::string file_name;                       // Original filename
    std::string file_type;                       // "image", "audio", "document"
    std::string file_path;                       // Internal storage path
    size_t file_size;                            // Bytes
    std::optional<std::string> thumbnail_path;   // For images
    std::optional<std::string> waveform_path;    // For audio
    int64_t created_at;
};
```

### 9.2 Note Engine API

```cpp
class NoteEngine {
public:
    // CRUD
    Result<Note> createNote(const NoteCreateParams& params);
    Result<Note> getNote(int note_id);
    Result<Note> getNoteByUUID(const std::string& uuid);
    Result<Note> updateNote(const NoteUpdateParams& params);
    Result<void> deleteNote(int note_id);  // Soft delete
    Result<void> restoreNote(int note_id);  // Restore from trash
    Result<void> permanentlyDeleteNote(int note_id);  // Hard delete
    Result<int> deleteNotes(const std::vector<int>& note_ids);  // Bulk soft delete
    Result<int> purgeOldDeletedNotes();  // Auto-cleanup (30 days)

    // Queries (automatically filter out deleted notes)
    std::vector<Note> getNotesForProject(const std::string& project_uuid,
                                          const QueryOptions& options = {});
    std::vector<Note> getNotesAtTime(const std::string& project_uuid,
                                      double current_time_seconds);
    std::vector<Note> getNotesForTrack(const std::string& track_uuid);
    std::vector<Note> getNotesWithTagsAND(const std::string& project_uuid,
                                           const std::vector<std::string>& tags);
    std::vector<Note> getNotesWithTagsOR(const std::string& project_uuid,
                                          const std::vector<std::string>& tags);
    std::vector<Note> getNotesInFolder(int folder_id, bool recursive = false);
    std::vector<Note> getNotesInCollection(int collection_id);
    std::vector<Note> getUntaggedNotes(const std::string& project_uuid);
    std::vector<Note> getUnresolvedNotes(const std::string& project_uuid);
    std::vector<Note> getDeletedNotes(const std::string& project_uuid);  // Trash view

    // Search
    std::vector<Note> searchNotes(const std::string& project_uuid,
                                   const std::string& query);
    std::vector<SearchResult> searchNotesWithHighlights(const std::string& project_uuid,
                                                         const std::string& query);

    // Query builder (fluent API)
    NoteQuery query();

    // Associations
    Result<void> addTagsToNote(int note_id, const std::vector<std::string>& tags);
    Result<void> removeTagsFromNote(int note_id, const std::vector<std::string>& tags);
    std::vector<Tag> getNoteTags(int note_id);

    Result<void> addNoteToFolder(int note_id, int folder_id);
    Result<void> removeNoteFromFolder(int note_id, int folder_id);
    std::vector<Folder> getNoteFolders(int note_id);

    Result<void> addNoteToCollection(int note_id, int collection_id);
    std::vector<Collection> getNoteCollections(int note_id);

    std::vector<Mention> getNoteMentions(int note_id);
    std::vector<Note> getNotesWithMention(MentionType type, const std::string& name);

    // Attachments
    Result<Attachment> addAttachment(const AttachmentParams& params);
    std::vector<Attachment> getNoteAttachments(int note_id);
    Result<std::filesystem::path> getAttachmentPath(int attachment_id);
    Result<void> deleteAttachment(int attachment_id);
    StorageUsage getStorageUsage(const std::string& user_uuid);
    std::vector<std::filesystem::path> findOrphanedAttachments();

    // Time management
    Result<void> updateNoteTimeRange(int note_id, double start_seconds, double end_seconds);
    Result<void> recalculateTimeRanges(const std::string& project_uuid, double new_tempo);

    // Track resolution
    TrackResolutionStatus resolveNoteTrack(int note_id, const std::vector<Track>& current_tracks);
    TrackResolutionResult resolveAllTracks(const std::string& project_uuid,
                                            const std::vector<Track>& current_tracks);

private:
    Database& database_;
    TagManager& tag_manager_;
    TimeConverter& time_converter_;
    NoteTelemetry telemetry_;
};
```

### 9.3 Query Builder (Fluent API)

```cpp
class NoteQuery {
public:
    NoteQuery& project(const std::string& project_uuid);
    NoteQuery& tags(const std::vector<std::string>& tags, TagLogic logic = TagLogic::AND);
    NoteQuery& excludeTags(const std::vector<std::string>& tags);
    NoteQuery& timeRange(double start_seconds, double end_seconds);
    NoteQuery& track(const std::string& track_uuid);
    NoteQuery& folder(int folder_id, bool recursive = false);
    NoteQuery& collection(int collection_id);
    NoteQuery& untagged();
    NoteQuery& unresolved();
    NoteQuery& search(const std::string& query);
    NoteQuery& sortBy(SortField field, SortOrder order = SortOrder::DESC);
    NoteQuery& limit(int limit);
    NoteQuery& offset(int offset);

    std::vector<Note> execute();
    int count();  // Get count without fetching notes

private:
    // Query state
    std::optional<std::string> project_uuid_;
    std::vector<std::string> include_tags_;
    std::vector<std::string> exclude_tags_;
    TagLogic tag_logic_ = TagLogic::AND;
    // ... more state
};

// Usage:
auto notes = note_engine.query()
    .project(project_uuid)
    .tags({"mixing", "vocal"}, TagLogic::AND)
    .excludeTags({"completed"})
    .timeRange(45.0, 80.0)
    .sortBy(SortField::MODIFIED_AT, SortOrder::DESC)
    .limit(50)
    .execute();
```

---

## 10. Testing Requirements

### 10.1 Unit Tests

**REQ-TEST-NOTE-001: CRUD Operations**

- Create note with minimal fields
- Create note with all fields
- Get note by ID
- Get note by UUID
- Update note content
- Update note time range
- Update note track
- Delete note
- Bulk delete notes

**REQ-TEST-NOTE-002: Query Operations**

- Get notes for project
- Get notes at specific time
- Get notes for track
- Filter by tags (AND/OR/NOT logic)
- Filter by folder (recursive/non-recursive)
- Filter by collection
- Get untagged notes
- Get unresolved notes

**REQ-TEST-NOTE-003: Search**

- Search by keyword
- Search by multiple keywords (AND logic)
- Search with tag syntax (#tag)
- Search with mention syntax (@plugin)
- Case-insensitive search
- Empty search (returns all)

**REQ-TEST-NOTE-004: Time Conversion**

- Seconds to bar/beat
- Bar/beat to seconds
- Recalculate on tempo change
- Handle edge cases (tempo=0, negative time)

**REQ-TEST-NOTE-005: Track Resolution**

- Resolve by UUID (success)
- Resolve by position (warning)
- Unresolved (no match)
- Bulk resolution

### 10.2 Integration Tests

**REQ-TEST-NOTE-010: Note Lifecycle**

- Create note → Add tags → Add to folder → Update content → Delete
- Verify associations cleaned up after delete

**REQ-TEST-NOTE-011: Complex Queries**

- Multi-filter queries (project + tags + time + track)
- Query builder chaining
- Pagination with sorting

**REQ-TEST-NOTE-012: Cross-Component**

- Create note → Export → Delete → Import → Verify identical
- Parse DAW project → Create notes → Reparse → Verify track resolution

### 10.3 Performance Tests

**REQ-TEST-NOTE-020: Scalability**

- Create 10,000 notes
- Query 10,000 notes (various filters)
- Search 10,000 notes
- Bulk operations on 1,000 notes
- Measure time and memory usage

**REQ-TEST-NOTE-021: Index Effectiveness**

- Verify queries use indices (EXPLAIN QUERY PLAN in SQLite)
- No full table scans for common queries

---

## 11. Implementation Notes

### 11.1 C++ Best Practices

**Use RAII for Database Transactions:**

```cpp
class Transaction {
public:
    Transaction(Database& db) : db_(db) {
        db_.execute("BEGIN TRANSACTION");
    }

    ~Transaction() {
        if (!committed_) {
            db_.execute("ROLLBACK");
        }
    }

    void commit() {
        db_.execute("COMMIT");
        committed_ = true;
    }

private:
    Database& db_;
    bool committed_ = false;
};

// Usage:
Result<void> bulkDeleteNotes(const std::vector<int>& note_ids) {
    Transaction txn(database_);

    for (int note_id : note_ids) {
        auto result = deleteNote(note_id);
        if (result.isErr()) {
            return result;  // Rollback happens automatically
        }
    }

    txn.commit();
    return Ok();
}
```

**Use Prepared Statements for Performance:**

```cpp
class NoteEngine {
private:
    // Prepare commonly used statements once
    std::unique_ptr<PreparedStatement> get_note_stmt_;
    std::unique_ptr<PreparedStatement> get_notes_for_project_stmt_;

public:
    NoteEngine() {
        // Prepare on initialization
        get_note_stmt_ = database_.prepare("SELECT * FROM notes WHERE id = ?");
        get_notes_for_project_stmt_ = database_.prepare(
            "SELECT * FROM notes WHERE project_uuid = ? ORDER BY created_at DESC"
        );
    }

    Result<Note> getNote(int note_id) {
        // Reuse prepared statement
        get_note_stmt_->reset();
        get_note_stmt_->bind(1, note_id);
        return get_note_stmt_->executeQuery<Note>();
    }
};
```

### 11.2 Query Optimization Tips

**Use Covering Indices:**

```sql
-- Index for time range queries (common in HUD)
CREATE INDEX idx_notes_time_project ON notes(project_uuid, time_start_seconds, time_end_seconds);

-- Index for tag queries
CREATE INDEX idx_note_tags_tag_note ON note_tags(tag_id, note_id);

-- Covering index: Includes frequently accessed fields
CREATE INDEX idx_notes_project_created ON notes(project_uuid, created_at, id);
```

**Use EXPLAIN QUERY PLAN:**

```cpp
// During development, verify index usage
auto plan = database_.execute("EXPLAIN QUERY PLAN SELECT * FROM notes WHERE project_uuid = ?");
// Check that plan uses index, not full scan
```

---

## 11. Database Performance Telemetry

### 11.1 Purpose

Collect anonymous performance metrics to:

- Identify slow queries in production
- Optimize database indices based on real usage
- Detect performance regressions
- Understand query patterns across user base
- Plan for scalability improvements

### 11.2 Privacy-First Principles

**REQ-NOTE-TELEMETRY-001: User Consent**

- **Priority:** P0 (Must Have)
- **Description:** Respect user's tracking preference
- **Acceptance Criteria:**
  - Check `user.tracking_enabled` before sending telemetry
  - No telemetry if user opted out
  - Integrated with general plugin telemetry system
- **Rationale:** User privacy and trust

**REQ-NOTE-TELEMETRY-002: No PII in Performance Telemetry**

- **Priority:** P0 (Must Have)
- **Description:** Never include sensitive data in performance metrics
- **Acceptance Criteria:**
  - DO NOT send: note content, project names, user UUIDs, file paths
  - DO send: query types, execution times, result counts, database sizes
  - All metrics are anonymous and aggregated
- **Rationale:** GDPR compliance, user trust

### 11.3 Telemetry Events

**Event 1: Query Execution**

```json
{
  "event": "note_query_executed",
  "timestamp": 1696723200,
  "properties": {
    "query_type": "get_notes_for_project|search_notes|filter_by_tags|...",
    "execution_time_ms": 45,
    "result_count": 23,
    "used_index": true,
    "filters_used": ["project", "tags", "time_range"],
    "filter_count": 3,
    "sort_field": "modified_at",
    "pagination": true,
    "session_id": "abc123"
  }
}
```

**Insights:**

- Which queries are slow? (execution_time_ms > 100)
- Are indices being used? (used_index = false → need new index)
- What filter combinations are common? (optimize for these)
- How many results do queries typically return? (pagination needed?)

**Event 2: CRUD Operation**

```json
{
  "event": "note_crud_operation",
  "timestamp": 1696723200,
  "properties": {
    "operation": "create|read|update|delete",
    "execution_time_ms": 8,
    "note_size_bytes": 1524,
    "attachment_count": 2,
    "tag_count": 4,
    "has_time_range": true,
    "has_track": true,
    "session_id": "abc123"
  }
}
```

**Insights:**

- Are CRUD operations fast? (< 10ms target)
- What's typical note size? (impacts query performance)
- How many attachments/tags per note? (impacts storage/queries)

**Event 3: Slow Query Detection**

```json
{
  "event": "slow_query_detected",
  "timestamp": 1696723200,
  "properties": {
    "query_type": "search_notes",
    "execution_time_ms": 450,
    "result_count": 1234,
    "database_size_mb": 250,
    "note_count": 5000,
    "used_index": false,
    "session_id": "abc123"
  }
}
```

**Threshold:** Log if query > 200ms

**Insights:**

- Which specific queries are problematic?
- Correlation with database size?
- Missing indices?

**Event 4: Database Statistics**

```json
{
  "event": "database_stats",
  "timestamp": 1696723200,
  "properties": {
    "database_size_mb": 150,
    "note_count": 3500,
    "attachment_count": 850,
    "attachment_total_size_mb": 1200,
    "avg_note_size_bytes": 2048,
    "avg_attachments_per_note": 0.24,
    "avg_tags_per_note": 3.2,
    "deleted_notes_count": 45,
    "largest_note_size_bytes": 98304,
    "session_id": "abc123"
  }
}
```

**Frequency:** Sent once per session (plugin load)

**Insights:**

- How big are user databases getting?
- Are attachments dominating storage?
- Distribution of note sizes (outliers?)

**Event 5: Index Usage Analysis**

```json
{
  "event": "index_usage_analysis",
  "timestamp": 1696723200,
  "properties": {
    "query_type": "filter_by_tags_and",
    "index_used": "idx_note_tags_tag_note",
    "rows_examined": 50,
    "rows_returned": 12,
    "query_plan": "SEARCH note_tags USING INDEX",
    "execution_time_ms": 15,
    "session_id": "abc123"
  }
}
```

**Collection:** Sample 5% of queries (not all)

**Insights:**

- Are queries using correct indices?
- Do we need composite indices?
- Query plan optimization opportunities

**Event 6: Attachment Operation**

```json
{
  "event": "attachment_operation",
  "timestamp": 1696723200,
  "properties": {
    "operation": "add|delete|download",
    "file_type": "image|audio|document",
    "file_size_mb": 15.3,
    "upload_time_ms": 1200,
    "storage_quota_used_percent": 65.0,
    "session_id": "abc123"
  }
}
```

**Insights:**

- Are uploads fast enough?
- What file types are most common?
- Are users hitting storage limits?

### 11.4 Implementation

**Telemetry Client Integration:**

```cpp
class NoteTelemetry {
private:
    TelemetryClient* telemetry_client_;
    std::string session_id_;
    bool tracking_enabled_;

public:
    void trackQueryExecution(
        const std::string& query_type,
        std::chrono::milliseconds execution_time,
        int result_count,
        bool used_index,
        const std::vector<std::string>& filters = {}
    ) {
        if (!tracking_enabled_) return;

        nlohmann::json event;
        event["event"] = "note_query_executed";
        event["timestamp"] = std::time(nullptr);
        event["properties"]["query_type"] = query_type;
        event["properties"]["execution_time_ms"] = execution_time.count();
        event["properties"]["result_count"] = result_count;
        event["properties"]["used_index"] = used_index;
        event["properties"]["filters_used"] = filters;
        event["properties"]["filter_count"] = filters.size();
        event["properties"]["session_id"] = session_id_;

        telemetry_client_->sendEvent(event);

        // Also log slow queries
        if (execution_time.count() > 200) {
            trackSlowQuery(query_type, execution_time, result_count, used_index);
        }
    }

    void trackCRUDOperation(
        const std::string& operation,
        std::chrono::milliseconds execution_time,
        size_t note_size_bytes,
        int attachment_count,
        int tag_count
    ) {
        if (!tracking_enabled_) return;

        nlohmann::json event;
        event["event"] = "note_crud_operation";
        event["timestamp"] = std::time(nullptr);
        event["properties"]["operation"] = operation;
        event["properties"]["execution_time_ms"] = execution_time.count();
        event["properties"]["note_size_bytes"] = note_size_bytes;
        event["properties"]["attachment_count"] = attachment_count;
        event["properties"]["tag_count"] = tag_count;
        event["properties"]["session_id"] = session_id_;

        telemetry_client_->sendEvent(event);
    }

    // Similar methods for other events...
};
```

**Automatic Query Profiling:**

```cpp
class NoteEngine {
private:
    NoteTelemetry telemetry_;

public:
    std::vector<Note> getNotesForProject(
        const std::string& project_uuid,
        const QueryOptions& options = {}
    ) {
        // Start timer
        auto start = std::chrono::high_resolution_clock::now();

        // Execute query
        std::vector<Note> notes = database_.query<Note>(
            "SELECT * FROM notes WHERE project_uuid = ? AND is_deleted = 0 "
            "ORDER BY created_at DESC LIMIT ? OFFSET ?",
            project_uuid, options.limit, options.offset
        );

        // Calculate execution time
        auto end = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

        // Check if index was used (optional: analyze query plan)
        bool used_index = checkIndexUsage("idx_notes_project_created");

        // Track telemetry
        telemetry_.trackQueryExecution(
            "get_notes_for_project",
            duration,
            notes.size(),
            used_index,
            {"project"}
        );

        return notes;
    }

    // Helper: Check if query used an index
    bool checkIndexUsage(const std::string& expected_index) {
        // Use EXPLAIN QUERY PLAN (optional, adds overhead)
        auto plan = database_.execute("EXPLAIN QUERY PLAN ...");
        return plan.find(expected_index) != std::string::npos;
    }
};
```

**Performance Wrapper (DRY Approach):**

```cpp
template<typename Func>
auto withTelemetry(
    NoteTelemetry& telemetry,
    const std::string& query_type,
    Func&& func
) {
    auto start = std::chrono::high_resolution_clock::now();
    auto result = func();
    auto end = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);

    // Determine result count based on return type
    int result_count = 0;
    if constexpr (std::is_same_v<decltype(result), std::vector<Note>>) {
        result_count = result.size();
    }

    telemetry.trackQueryExecution(query_type, duration, result_count, true);
    return result;
}

// Usage:
auto notes = withTelemetry(telemetry_, "get_notes_for_project", [&]() {
    return database_.query<Note>(...);
});
```

### 11.5 Analytics Queries

**BigQuery SQL Examples:**

```sql
-- Find slowest queries in last 7 days
SELECT
  query_type,
  AVG(execution_time_ms) as avg_time_ms,
  MAX(execution_time_ms) as max_time_ms,
  COUNT(*) as query_count,
  AVG(result_count) as avg_results
FROM note_telemetry.query_execution
WHERE date >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
GROUP BY query_type
ORDER BY avg_time_ms DESC
LIMIT 10;

-- Queries not using indices (need optimization)
SELECT
  query_type,
  COUNT(*) as count,
  AVG(execution_time_ms) as avg_time_ms
FROM note_telemetry.query_execution
WHERE used_index = false
  AND date >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
GROUP BY query_type
ORDER BY count DESC;

-- Database size distribution (percentiles)
SELECT
  APPROX_QUANTILES(database_size_mb, 100)[OFFSET(50)] as median_size_mb,
  APPROX_QUANTILES(database_size_mb, 100)[OFFSET(90)] as p90_size_mb,
  APPROX_QUANTILES(database_size_mb, 100)[OFFSET(99)] as p99_size_mb,
  MAX(database_size_mb) as max_size_mb
FROM note_telemetry.database_stats
WHERE date >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY);

-- Correlation: database size vs query performance
SELECT
  CASE
    WHEN database_size_mb < 50 THEN '0-50MB'
    WHEN database_size_mb < 100 THEN '50-100MB'
    WHEN database_size_mb < 200 THEN '100-200MB'
    ELSE '200MB+'
  END as size_bucket,
  AVG(execution_time_ms) as avg_query_time_ms,
  COUNT(*) as query_count
FROM note_telemetry.query_execution q
JOIN note_telemetry.database_stats s
  ON q.session_id = s.session_id
GROUP BY size_bucket
ORDER BY size_bucket;
```

### 11.6 Decision Framework

**Optimization Triggers:**

| Metric | Threshold | Action |
|--------|-----------|--------|
| `avg_query_time_ms > 100` | Slow queries | Add index, optimize SQL |
| `used_index = false` in > 10% queries | Missing indices | Analyze query plans, add composite indices |
| `database_size_mb > 500` | Large databases | Test scalability, add pagination |
| `slow_query_detected` count > 100/day | Frequent slowness | Priority bug fix |
| `attachment_total_size_mb > 1500` | Storage issues | Increase quota or add compression |
| `avg_attachments_per_note > 5` | Heavy attachment use | Optimize attachment loading |

**Example Decision Flow:**

```
Observed: avg_query_time_ms for "search_notes" = 350ms (slow)
Investigation: Check used_index = false in 70% of searches
Finding: Full-text search doesn't use index
Hypothesis: SQLite FTS (full-text search) not configured
Action: Create FTS virtual table for notes content
Deploy: Update to V1.1 with FTS index
Measure: avg_query_time_ms drops to 50ms
Decision: Keep FTS, document in V2 improvements
```

### 11.7 Privacy & Performance

**REQ-NOTE-TELEMETRY-010: Minimal Overhead**

- **Priority:** P0 (Must Have)
- **Description:** Telemetry must not degrade query performance
- **Acceptance Criteria:**
  - Timing overhead: < 1ms per query
  - No synchronous network calls (async queue)
  - Sample queries if volume too high (5% sampling)
  - Disable index usage analysis in production (expensive)
- **Rationale:** User experience > telemetry

**REQ-NOTE-TELEMETRY-011: Data Retention**

- **Priority:** P1 (Should Have)
- **Description:** Limit telemetry data retention
- **Acceptance Criteria:**
  - Raw events deleted after 90 days
  - Aggregated metrics retained for 2 years
  - User can request data deletion
- **Rationale:** Privacy compliance, storage costs

### 11.8 Testing Telemetry

**REQ-TEST-TELEMETRY-001: Telemetry Integration Tests**

- Verify events sent when tracking enabled
- Verify NO events sent when tracking disabled
- Verify correct event structure
- Verify no PII in telemetry (automated checks)

**REQ-TEST-TELEMETRY-002: Performance Tests**

- Verify telemetry overhead < 1ms per query
- Verify no blocking on telemetry calls
- Verify queue doesn't grow unbounded

---

## 12. V2/V3 Considerations

### 12.1 Notes vs Tasks (V2)

When adding tasks in V2, you'll likely need:

**Options:**

1. **Separate tables** (notes and tasks are distinct entities)
   - Pros: Clean separation, different schemas
   - Cons: Duplicate code for common operations

2. **Shared base table** (notes and tasks inherit from "items")
   - Pros: Shared search/filtering logic
   - Cons: More complex schema, null fields

**Recommendation:** Start with separate `tasks` table in V2. If you find significant code duplication, refactor to shared base later.

**What might change:**

- Query API might need abstraction (search notes AND tasks)
- Tagging/folder systems already work (many-to-many)
- Time ranges already work (tasks have deadlines = time ranges)
- New fields: status (todo/in-progress/done), priority, assignee

**Note Templates (V2):**

- Add `templates` table (similar to notes, but marked as template)
- "New note from template" action duplicates template content
- User can create personal templates
- Useful for repetitive note structures (e.g., "Mixing Checklist", "Session Notes")

### 12.2 Attachments in Cloud Backup (V2)

When adding sharing in V3, you'll need:

**Authorization:**

- Check `author_uuid` matches current user for write operations
- Add `permissions` table (user_uuid, note_id, permission_level)
- Add `shared_notes` table (note_id, shared_with_user_uuid)

**Real-time Sync:**

- Operational Transform or CRDTs for concurrent editing
- WebSocket connection for real-time updates
- Conflict resolution (last-write-wins vs merge)

**Schema changes:**

- Add `last_synced_at` timestamp
- Add `sync_status` field (synced/pending/conflict)
- Add `version` field for conflict detection

**Note Engine API additions:**

```cpp
// V3: Check permissions before operations
Result<Note> updateNote(const NoteUpdateParams& params, const std::string& user_uuid);
bool canEditNote(int note_id, const std::string& user_uuid);
Result<void> shareNote(int note_id, const std::string& share_with_user_uuid, PermissionLevel level);
```

**Recommendation:** Don't design for this now. Build V1, learn from usage, then tackle V2/V3 with real insights.

---

## 13. Acceptance Criteria

### 13.1 V1 Success Criteria

**Must Have (P0):**

- ✅ Create, read, update, soft delete notes
- ✅ Restore deleted notes from trash (30-day window)
- ✅ Permanently delete notes (from trash only)
- ✅ Query by project, time range, track, tags
- ✅ Full-text search
- ✅ Tag associations (add/remove/query)
- ✅ Attachment support (images, audio, documents)
- ✅ Attachment validation (file type, size limits)
- ✅ Storage quota management (2GB limit)
- ✅ Time range conversion (seconds ↔ bar/beat)
- ✅ Track resolution (UUID match → position fallback → unresolved)
- ✅ Database performance telemetry (query times, slow query detection)
- ✅ Performance: < 100ms queries for 1000 notes
- ✅ Security: SQL injection prevention, input validation, file type validation
- ✅ Transactions: Atomic bulk operations

**Should Have (P1):**

- ✅ Folder associations
- ✅ Collection associations
- ✅ Query builder (fluent API)
- ✅ Pagination and sorting
- ✅ Search with tag syntax (#tag)
- ✅ Untagged/unresolved note filters
- ✅ Bulk soft delete
- ✅ Auto-purge deleted notes (30 days)
- ✅ Image thumbnails for attachments
- ✅ Export/import with attachments
- ✅ Storage usage tracking
- ✅ Telemetry: index usage analysis, database statistics

**Nice to Have (P2):**

- ✅ Search highlighting
- ✅ Search with mention syntax (@plugin)
- ✅ Mention reverse lookup
- ✅ Audio waveform previews
- ✅ Orphaned attachment cleanup

---

## 14. Open Questions

1. **Should we support note templates or snippets in V1?**
   - User creates template note, duplicates it for new notes
   - **Decision:** Defer to V2 (added to V2/V3 considerations)

2. **Should deleted notes go to trash/archive or be permanently deleted?**
   - Trash: Soft delete (is_deleted flag), can recover within 30 days
   - Permanent: Hard delete (cannot recover)
   - **Decision:** ✅ Soft delete with 30-day trash (implemented in REQ-NOTE-030-035)

3. **Should we support note attachments (audio, images) in V1?**
   - Would require file management, storage quotas, security validation
   - **Decision:** ✅ Yes, full attachment support in V1 (implemented in §5)

4. **How to handle extremely long notes (> 1MB)?**
   - Current limit: 1MB
   - Option: Paginated loading, show first 100KB with "Load more" button
   - **Decision:** ✅ Hard limit of 1MB for V1, revisit if users hit it

5. **How to monitor database performance across clients?**
   - **Decision:** ✅ Database performance telemetry implemented (§11)
   - Tracks query times, slow queries, index usage, database size
   - Privacy-first: no PII, respects opt-out preference

### New Questions for Implementation

1. **Should we support audio playback directly in note editor?**
   - Option A: Inline player with play/pause/seek controls
   - Option B: Open in external app only
   - **Decision:** ✅ Inline player for V1 (REQ-NOTE-142)

2. **How to handle attachment synchronization in future cloud backup (V2)?**
   - Option A: Sync all attachments (slow, expensive storage)
   - Option B: Sync only metadata, download on-demand
   - **Decision:** ✅ Defer to V2 design

3. **Should we support drag-and-drop for attachments?**
   - Drag audio file from DAW onto note → auto-attach
   - **Decision:** ✅ Yes for V1 (REQ-NOTE-150)

---

## 15. Document Revision History

| Version | Date       | Author | Changes                                                    |
|---------|------------|--------|------------------------------------------------------------|
| 1.0     | 2025-10-07 | Team   | Initial requirements document (V1)                         |
| 1.1     | 2025-10-07 | Team   | Added soft delete (§2.4), attachments (§5), telemetry (§11) |

---

**Next Steps:**

1. Review and approve requirements
2. Implement core CRUD operations
3. Implement query system with proper indices
4. Implement search functionality
5. Write comprehensive test suite (unit, integration, performance)
6. Profile and optimize queries
7. Integrate with other components (DAW Parser, Tagging, Import/Export)
