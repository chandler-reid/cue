# Tagging System - Requirements Document

**Component:** Note Tagging & Organization System
**Version:** 1.0
**Last Updated:** 2025-10-07
**Owner:** Core Engine Team
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

The Tagging System enables flexible, non-hierarchical organization of notes through user-defined labels. Tags complement the folder/collection system by providing a lightweight, cross-cutting categorization method that allows notes to belong to multiple categories simultaneously.

### 1.2 Scope

- **In Scope:**
  - Tag creation, renaming, deletion, and merging
  - Multiple tags per note (many-to-many relationship)
  - Tag autocomplete and suggestions
  - Tag-based filtering and search
  - Tag management UI (browser, statistics)
  - Tag colors/styling
  - Bulk tagging operations
  - Tag validation and normalization
  - Tag import/export (metadata preservation)
  - Performance optimization (indexing, caching)

- **Out of Scope (V1):**
  - Hierarchical tags (e.g., "mixing/vocal/reverb")
  - Tag synonyms or aliases
  - Smart/automatic tagging based on content analysis
  - Tag sharing between users (cloud feature)
  - Tag templates or presets
  - Tag-based permissions (V2 multi-user feature)

### 1.3 Dependencies

- SQLite database (tag storage)
- Note Engine (tag-note associations)
- Manager Window UI (tag management interface)
- Import/Export System (tag preservation)

---

## 2. Functional Requirements - Tag Management

### 2.1 Tag Creation

**REQ-TAG-001: Create Tag from Note Editor**

- **Priority:** P0 (Must Have)
- **Description:** Users can create new tags while editing a note
- **Acceptance Criteria:**
  - Type tag name in tag input field
  - Tag created on-the-fly if it doesn't exist
  - Tag immediately associated with current note
  - Tag persisted to database
  - UI updates to show new tag
- **Rationale:** Friction-free tagging workflow

**REQ-TAG-002: Tag Name Validation**

- **Priority:** P0 (Must Have)
- **Description:** Enforce rules for valid tag names
- **Acceptance Criteria:**
  - Minimum length: 1 character
  - Maximum length: 50 characters
  - Allowed characters: letters, numbers, hyphens, underscores, spaces
  - Not allowed: `/\:*?"<>|` (filesystem conflicts)
  - Leading/trailing whitespace trimmed automatically
  - Case-insensitive uniqueness ("Mixing" and "mixing" are the same tag)
  - Cannot be empty or whitespace-only
- **Rationale:** Consistency and database integrity

**REQ-TAG-003: Tag Name Normalization**

- **Priority:** P1 (Should Have)
- **Description:** Automatically normalize tag names for consistency
- **Acceptance Criteria:**
  - Convert to lowercase for storage (display in original case)
  - Replace multiple consecutive spaces with single space
  - Trim whitespace
  - Example: "  VOCAL  Mixing  " → stored as "vocal mixing", displayed as user typed
- **Rationale:** Prevents duplicate tags with different capitalization/spacing

**REQ-TAG-004: Tag Color Assignment**

- **Priority:** P1 (Should Have)
- **Description:** Allow users to assign colors to tags for visual organization
- **Acceptance Criteria:**
  - Default: Auto-generated color from hash of tag name (consistent across notes)
  - User can override with custom color (hex code or color picker)
  - Color displayed in tag pills/badges throughout UI
  - Color persists across sessions
- **Rationale:** Visual scanning and organization

**REQ-TAG-005: Reserved Tag Names**

- **Priority:** P2 (Nice to Have)
- **Description:** Prevent use of system-reserved tag names
- **Acceptance Criteria:**
  - Reserved tags: "all", "none", "untagged" (used for filtering)
  - Show error if user tries to create reserved tag
  - Suggest alternatives (e.g., "all-notes" instead of "all")
- **Rationale:** Avoids conflicts with system filters

### 2.2 Tag Assignment to Notes

**REQ-TAG-010: Add Tag to Note**

- **Priority:** P0 (Must Have)
- **Description:** Associate one or more tags with a note
- **Acceptance Criteria:**
  - Note can have 0 to 50 tags (performance limit)
  - Tags stored in many-to-many relationship table
  - Duplicate tag assignments prevented (no-op if already tagged)
  - Adding tag updates note's `modified_at` timestamp
- **Rationale:** Core tagging functionality

**REQ-TAG-011: Remove Tag from Note**

- **Priority:** P0 (Must Have)
- **Description:** Disassociate a tag from a note
- **Acceptance Criteria:**
  - Remove tag-note association from database
  - Tag itself remains in system (available for other notes)
  - Removing tag updates note's `modified_at` timestamp
  - UI updates immediately
- **Rationale:** Tag management flexibility

**REQ-TAG-012: Bulk Tag Operations**

- **Priority:** P1 (Should Have)
- **Description:** Apply or remove tags from multiple notes at once
- **Acceptance Criteria:**
  - Select multiple notes in Manager window
  - "Add Tags..." action opens tag selector
  - "Remove Tags..." action removes selected tags from all selected notes
  - Operation is atomic (all succeed or all fail)
  - Confirmation dialog for > 10 notes
- **Rationale:** Efficient organization of large note libraries

**REQ-TAG-013: Tag Suggestions During Input**

- **Priority:** P1 (Should Have)
- **Description:** Show autocomplete suggestions while typing tag names
- **Acceptance Criteria:**
  - Dropdown appears after typing 1+ characters
  - Suggestions based on:
    - Existing tags matching input (fuzzy search)
    - Most frequently used tags
    - Recently used tags (last 10)
  - Up to 10 suggestions shown
  - Keyboard navigation (arrow keys, Enter to select)
  - Escape to dismiss
- **Rationale:** Prevents duplicate tags with typos, speeds up workflow

**REQ-TAG-014: Tag Input Methods**

- **Priority:** P0 (Must Have)
- **Description:** Multiple ways to add tags to notes
- **Acceptance Criteria:**
  - **Method 1:** Tag input field in note editor (type and press Enter)
  - **Method 2:** Tag browser/picker (click existing tags to add)
  - **Method 3:** Drag-and-drop tag onto note (from sidebar)
  - All methods result in same database operation
- **Rationale:** Accommodate different user preferences

### 2.3 Tag Editing

**REQ-TAG-020: Rename Tag (Global)**

- **Priority:** P0 (Must Have)
- **Description:** Rename a tag and update all notes using it
- **Acceptance Criteria:**
  - Right-click tag in tag browser → "Rename..."
  - Dialog prompts for new name
  - Validation rules applied (REQ-TAG-002)
  - All notes with old tag updated to new tag name
  - Operation is atomic (transaction)
  - Undo support (mark old tag as deleted, create new tag, migrate associations)
- **Rationale:** Fix typos or improve tag names over time

**REQ-TAG-021: Merge Tags**

- **Priority:** P1 (Should Have)
- **Description:** Combine duplicate or similar tags into one
- **Acceptance Criteria:**
  - Select 2+ tags in tag browser → "Merge Tags..."
  - User chooses which tag name to keep
  - All notes with any merged tag get reassigned to kept tag
  - Duplicate associations removed (note tagged with both merging tags only gets one association)
  - Merged tags deleted after migration
  - Confirmation dialog with preview of affected notes
- **Rationale:** Clean up tag proliferation (e.g., merge "vocals" and "vocal")

**REQ-TAG-022: Delete Tag**

- **Priority:** P0 (Must Have)
- **Description:** Remove a tag from the system
- **Acceptance Criteria:**
  - Right-click tag → "Delete Tag..."
  - Confirmation dialog shows number of notes using this tag
  - Options:
    - **Remove tag from all notes** (default)
    - **Cancel** (abort operation)
  - Tag and all associations deleted in single transaction
  - Cannot be undone (warn user)
- **Rationale:** Remove obsolete or mistaken tags

**REQ-TAG-023: Tag Color Customization**

- **Priority:** P2 (Nice to Have)
- **Description:** Change tag color after creation
- **Acceptance Criteria:**
  - Right-click tag → "Change Color..."
  - Color picker dialog (hex input or visual picker)
  - Color updates immediately in UI
  - Color persists across sessions
  - Option to "Reset to Default" (auto-generated color)
- **Rationale:** Personalization and organization

### 2.4 Tag Organization

**REQ-TAG-030: Tag Browser/Explorer**

- **Priority:** P1 (Should Have)
- **Description:** Dedicated UI section for browsing and managing all tags
- **Acceptance Criteria:**
  - Sidebar in Manager window shows "Tags" section
  - Lists all tags alphabetically
  - Shows note count next to each tag (e.g., "mixing (23)")
  - Click tag to filter notes by that tag
  - Right-click tag for context menu (rename, delete, merge, change color)
  - Search/filter tags by name
- **Rationale:** Central tag management hub

**REQ-TAG-031: Tag Cloud Visualization**

- **Priority:** P2 (Nice to Have)
- **Description:** Visual representation of tags sized by usage frequency
- **Acceptance Criteria:**
  - Optional view mode in tag browser
  - Tag size proportional to note count
  - Click tag to filter notes
  - Color-coded by tag color
  - Minimum 5 tags to display (otherwise falls back to list)
- **Rationale:** Quick visual overview of tag usage

**REQ-TAG-032: Tag Statistics**

- **Priority:** P2 (Nice to Have)
- **Description:** Show analytics about tag usage
- **Acceptance Criteria:**
  - View accessible from tag browser (info icon)
  - Displays:
    - Total unique tags
    - Most used tags (top 10)
    - Least used tags (bottom 10, candidates for deletion)
    - Orphaned tags (0 notes, candidates for cleanup)
    - Average tags per note
  - Exportable as CSV or JSON
- **Rationale:** Helps users maintain clean tag taxonomy

**REQ-TAG-033: Orphaned Tag Cleanup**

- **Priority:** P2 (Nice to Have)
- **Description:** Automatically detect and suggest deletion of unused tags
- **Acceptance Criteria:**
  - Tag browser shows warning icon next to tags with 0 notes
  - "Clean Up Unused Tags" button in tag browser
  - Shows list of orphaned tags with "Delete All" option
  - Confirmation dialog before deletion
- **Rationale:** Prevent tag clutter from deleted notes

---

## 3. Functional Requirements - Tag-Based Filtering & Search

### 3.1 Filter by Tag

**REQ-TAG-040: Single Tag Filter**

- **Priority:** P0 (Must Have)
- **Description:** Show only notes with a specific tag
- **Acceptance Criteria:**
  - Click tag in tag browser → note list filters to only show notes with that tag
  - Active filter displayed in UI (e.g., "Filtered by: #mixing")
  - Clear filter button returns to unfiltered view
  - Filter persists during session (not across app restarts)
- **Rationale:** Core organizational feature

**REQ-TAG-041: Multiple Tag Filter (AND/OR Logic)**

- **Priority:** P1 (Should Have)
- **Description:** Filter notes by multiple tags with logical operators
- **Acceptance Criteria:**
  - Select multiple tags in tag browser
  - Toggle between AND/OR logic:
    - **AND:** Show notes with ALL selected tags (intersection)
    - **OR:** Show notes with ANY selected tag (union)
  - UI clearly indicates active logic mode
  - Example: Filter by "mixing" AND "vocal" shows only notes tagged with both
- **Rationale:** Complex filtering for large note libraries

**REQ-TAG-042: Exclude Tag Filter (NOT Logic)**

- **Priority:** P2 (Nice to Have)
- **Description:** Show notes WITHOUT a specific tag
- **Acceptance Criteria:**
  - Right-click tag → "Exclude Notes with This Tag"
  - Filter shows all notes EXCEPT those with excluded tag
  - Can combine with AND/OR filters
  - Example: Show "mixing" notes but NOT "completed" notes
- **Rationale:** Advanced filtering for specific workflows

**REQ-TAG-043: Filter Untagged Notes**

- **Priority:** P1 (Should Have)
- **Description:** Show all notes without any tags
- **Acceptance Criteria:**
  - Special filter option: "Untagged Notes"
  - Shows notes with 0 tags
  - Useful for finding notes that need categorization
- **Rationale:** Helps maintain organized note library

**REQ-TAG-044: Saved Tag Filters**

- **Priority:** P2 (Nice to Have)
- **Description:** Save frequently used tag filter combinations
- **Acceptance Criteria:**
  - "Save Current Filter" button in tag browser
  - Name the saved filter (e.g., "Mixing In Progress")
  - Saved filters appear in sidebar for quick access
  - Filters stored in user preferences
- **Rationale:** Streamlines repetitive filtering workflows

### 3.2 Tag-Based Search

**REQ-TAG-050: Search by Tag Name**

- **Priority:** P0 (Must Have)
- **Description:** Search notes by typing tag names
- **Acceptance Criteria:**
  - Search bar in Manager window supports tag syntax: `#tag_name`
  - Example: Search "#mixing #vocal" finds notes with both tags
  - Supports partial tag names: "#mix" matches "mixing", "mixer", "remix"
  - Case-insensitive
- **Rationale:** Quick keyboard-driven filtering

**REQ-TAG-051: Combined Tag + Content Search**

- **Priority:** P1 (Should Have)
- **Description:** Search notes by both tags and content
- **Acceptance Criteria:**
  - Search syntax: `#tag keyword`
  - Example: `#mixing reverb` finds notes tagged "mixing" containing "reverb"
  - Multiple tags supported: `#mixing #vocal compression`
  - Boolean logic: `#mixing AND reverb` or `#mixing OR reverb`
- **Rationale:** Powerful search for large note libraries

**REQ-TAG-052: Tag Search History**

- **Priority:** P2 (Nice to Have)
- **Description:** Remember recent tag searches
- **Acceptance Criteria:**
  - Search dropdown shows last 10 tag searches
  - Click to re-run search
  - History persists across sessions
  - "Clear History" option
- **Rationale:** Speeds up repetitive searches

---

## 4. Functional Requirements - Tag UI/UX

### 4.1 Tag Display

**REQ-TAG-060: Tag Pills/Badges**

- **Priority:** P0 (Must Have)
- **Description:** Visual representation of tags in UI
- **Acceptance Criteria:**
  - Tags displayed as rounded pills/badges with background color
  - Format: `#tag_name` or just `tag_name` (user preference)
  - Truncate long tag names with ellipsis (max 20 chars displayed)
  - Hover shows full tag name (tooltip)
  - Click tag pill to filter by that tag
  - Small "×" button to remove tag (when editing note)
- **Rationale:** Standard UI pattern, easily recognizable

**REQ-TAG-061: Tag Display in Note List**

- **Priority:** P1 (Should Have)
- **Description:** Show tags in note list/grid view
- **Acceptance Criteria:**
  - Each note card shows up to 3 tags (most recently added)
  - If > 3 tags, show "+2 more" indicator
  - Hover "+2 more" to see full tag list
  - Tags respect note card width (wrap or truncate)
- **Rationale:** Quick visual scanning of note categories

**REQ-TAG-062: Tag Display in Note Editor**

- **Priority:** P0 (Must Have)
- **Description:** Show and edit tags while editing note
- **Acceptance Criteria:**
  - Tag section at top or bottom of editor
  - All tags displayed (no limit)
  - Click "×" on tag to remove
  - Input field to add new tags
  - Autocomplete suggestions appear below input
- **Rationale:** Direct manipulation during editing

**REQ-TAG-063: Tag Display in HUD Window**

- **Priority:** P2 (Nice to Have)
- **Description:** Show tags in minimal HUD view
- **Acceptance Criteria:**
  - Show up to 2 tags per note in HUD (due to space constraints)
  - Small, subtle styling (doesn't dominate UI)
  - Click tag to filter (opens Manager window with filter active)
- **Rationale:** Contextual information without clutter

### 4.2 Tag Input UI

**REQ-TAG-070: Tag Input Field**

- **Priority:** P0 (Must Have)
- **Description:** Input field for adding tags to notes
- **Acceptance Criteria:**
  - Placeholder text: "Add tags..."
  - Type tag name and press Enter to add
  - Comma-separated input: "mixing, vocal, reverb" adds 3 tags at once
  - Paste comma-separated tags from clipboard
  - Clear input after tag added
- **Rationale:** Standard input pattern

**REQ-TAG-071: Tag Autocomplete Dropdown**

- **Priority:** P1 (Should Have)
- **Description:** Suggest existing tags while typing
- **Acceptance Criteria:**
  - Dropdown appears after 1 character typed
  - Shows up to 10 matching tags
  - Fuzzy matching: "mix" matches "mixing", "remix", "mixer"
  - Highlight matching portion of tag name
  - Keyboard navigation: Arrow keys, Enter to select, Escape to close
  - Mouse click to select
  - Show "Create new tag: <input>" option at bottom of dropdown
- **Rationale:** Prevents duplicate tags, speeds up tagging

**REQ-TAG-072: Tag Picker/Browser**

- **Priority:** P2 (Nice to Have)
- **Description:** Visual picker to select from all existing tags
- **Acceptance Criteria:**
  - Button to open tag picker dialog
  - Shows all tags as clickable pills
  - Search/filter tags in picker
  - Select multiple tags at once (checkboxes)
  - "Add Selected" button to add to note
- **Rationale:** Alternative to typing for users with many tags

**REQ-TAG-073: Recently Used Tags**

- **Priority:** P2 (Nice to Have)
- **Description:** Quick access to recently used tags
- **Acceptance Criteria:**
  - Section in tag input showing last 5 tags used
  - Click to add to current note
  - Updates dynamically as user adds tags
  - Persists across sessions (stored in preferences)
- **Rationale:** Speeds up repetitive tagging workflows

---

## 5. Data Model

### 5.1 Database Schema

```sql
-- Tags table
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,          -- Normalized (lowercase)
    display_name TEXT NOT NULL,         -- Original case for display
    color TEXT,                         -- Hex color (e.g., "#FF5733")
    created_at INTEGER NOT NULL,        -- Unix timestamp
    modified_at INTEGER NOT NULL,       -- Unix timestamp
    usage_count INTEGER DEFAULT 0       -- Cached count (updated on tag operations)
);

-- Note-to-Tag associations (many-to-many)
CREATE TABLE note_tags (
    note_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    added_at INTEGER NOT NULL,          -- Unix timestamp

    PRIMARY KEY (note_id, tag_id),
    FOREIGN KEY (note_id) REFERENCES notes(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

-- Indices for performance
CREATE INDEX idx_tags_name ON tags(name);
CREATE INDEX idx_note_tags_note ON note_tags(note_id);
CREATE INDEX idx_note_tags_tag ON note_tags(tag_id);
CREATE INDEX idx_tags_usage ON tags(usage_count DESC);
```

### 5.2 Tag Normalization Logic

```cpp
struct Tag {
    int id;
    std::string name;           // Normalized: "vocal mixing"
    std::string display_name;   // Original: "Vocal Mixing"
    std::string color;
    int64_t created_at;
    int64_t modified_at;
    int usage_count;
};

class TagNormalizer {
public:
    static std::string normalize(const std::string& input) {
        std::string result = input;

        // 1. Trim leading/trailing whitespace
        result = trim(result);

        // 2. Replace multiple spaces with single space
        result = std::regex_replace(result, std::regex("\\s+"), " ");

        // 3. Convert to lowercase (for uniqueness)
        std::transform(result.begin(), result.end(), result.begin(), ::tolower);

        // 4. Validate characters
        if (!std::regex_match(result, std::regex("[a-z0-9 _-]+"))) {
            throw std::invalid_argument("Invalid characters in tag name");
        }

        // 5. Validate length
        if (result.empty() || result.length() > 50) {
            throw std::invalid_argument("Tag name must be 1-50 characters");
        }

        return result;
    }

    static std::string generateColor(const std::string& tag_name) {
        // Generate deterministic color from tag name
        std::hash<std::string> hasher;
        size_t hash = hasher(tag_name);

        // Convert hash to RGB
        uint8_t r = (hash >> 16) & 0xFF;
        uint8_t g = (hash >> 8) & 0xFF;
        uint8_t b = hash & 0xFF;

        // Ensure reasonable contrast (not too dark)
        if (r < 100) r += 100;
        if (g < 100) g += 100;
        if (b < 100) b += 100;

        char color[8];
        snprintf(color, sizeof(color), "#%02X%02X%02X", r, g, b);
        return std::string(color);
    }
};
```

### 5.3 Tag Operations

```cpp
class TagManager {
public:
    // Create or get existing tag
    Result<Tag> getOrCreateTag(const std::string& input) {
        std::string normalized = TagNormalizer::normalize(input);

        // Check if tag exists (case-insensitive)
        auto existing = database_.getTagByName(normalized);
        if (existing) {
            return Ok(*existing);
        }

        // Create new tag
        Tag tag;
        tag.name = normalized;
        tag.display_name = input;  // Preserve original case
        tag.color = TagNormalizer::generateColor(normalized);
        tag.created_at = std::time(nullptr);
        tag.modified_at = tag.created_at;
        tag.usage_count = 0;

        database_.insert(tag);
        return Ok(tag);
    }

    // Add tag to note
    Result<void> addTagToNote(int note_id, const std::string& tag_name) {
        auto tag_result = getOrCreateTag(tag_name);
        if (tag_result.isErr()) {
            return Err(tag_result.error());
        }

        Tag tag = tag_result.value();

        // Check if already associated
        if (database_.hasNoteTag(note_id, tag.id)) {
            return Ok();  // No-op
        }

        // Create association
        const char* sql = "INSERT INTO note_tags (note_id, tag_id, added_at) VALUES (?, ?, ?)";
        database_.execute(sql, note_id, tag.id, std::time(nullptr));

        // Increment usage count
        database_.execute("UPDATE tags SET usage_count = usage_count + 1 WHERE id = ?", tag.id);

        // Update note's modified_at
        database_.execute("UPDATE notes SET modified_at = ? WHERE id = ?", std::time(nullptr), note_id);

        return Ok();
    }

    // Remove tag from note
    Result<void> removeTagFromNote(int note_id, int tag_id) {
        const char* sql = "DELETE FROM note_tags WHERE note_id = ? AND tag_id = ?";
        database_.execute(sql, note_id, tag_id);

        // Decrement usage count
        database_.execute("UPDATE tags SET usage_count = usage_count - 1 WHERE id = ?", tag_id);

        // Update note's modified_at
        database_.execute("UPDATE notes SET modified_at = ? WHERE id = ?", std::time(nullptr), note_id);

        return Ok();
    }

    // Rename tag globally
    Result<void> renameTag(int tag_id, const std::string& new_name) {
        std::string normalized = TagNormalizer::normalize(new_name);

        // Check if new name already exists
        auto existing = database_.getTagByName(normalized);
        if (existing && existing->id != tag_id) {
            return Err("A tag with this name already exists");
        }

        const char* sql = "UPDATE tags SET name = ?, display_name = ?, modified_at = ? WHERE id = ?";
        database_.execute(sql, normalized, new_name, std::time(nullptr), tag_id);

        return Ok();
    }

    // Merge multiple tags into one
    Result<void> mergeTags(const std::vector<int>& tag_ids, int keep_tag_id) {
        if (tag_ids.empty() || std::find(tag_ids.begin(), tag_ids.end(), keep_tag_id) == tag_ids.end()) {
            return Err("Invalid tag IDs for merge");
        }

        // Begin transaction
        database_.beginTransaction();

        try {
            // Reassign all note associations to kept tag
            for (int old_tag_id : tag_ids) {
                if (old_tag_id == keep_tag_id) continue;

                // Get all notes with old tag
                const char* sql = "SELECT note_id FROM note_tags WHERE tag_id = ?";
                auto note_ids = database_.query<int>(sql, old_tag_id);

                for (int note_id : note_ids) {
                    // Add to kept tag (if not already)
                    const char* insert_sql = R"(
                        INSERT OR IGNORE INTO note_tags (note_id, tag_id, added_at)
                        VALUES (?, ?, ?)
                    )";
                    database_.execute(insert_sql, note_id, keep_tag_id, std::time(nullptr));

                    // Remove old tag
                    database_.execute("DELETE FROM note_tags WHERE note_id = ? AND tag_id = ?",
                                     note_id, old_tag_id);
                }

                // Delete old tag
                database_.execute("DELETE FROM tags WHERE id = ?", old_tag_id);
            }

            // Recalculate usage count for kept tag
            const char* count_sql = "SELECT COUNT(*) FROM note_tags WHERE tag_id = ?";
            int usage_count = database_.queryScalar<int>(count_sql, keep_tag_id);
            database_.execute("UPDATE tags SET usage_count = ? WHERE id = ?", usage_count, keep_tag_id);

            database_.commitTransaction();
            return Ok();

        } catch (const std::exception& e) {
            database_.rollbackTransaction();
            return Err(std::string("Merge failed: ") + e.what());
        }
    }

    // Delete tag and all associations
    Result<void> deleteTag(int tag_id) {
        // Cascade delete handles note_tags associations
        database_.execute("DELETE FROM tags WHERE id = ?", tag_id);
        return Ok();
    }

    // Get autocomplete suggestions
    std::vector<Tag> getSuggestions(const std::string& query, int limit = 10) {
        std::string normalized = TagNormalizer::normalize(query);

        const char* sql = R"(
            SELECT * FROM tags
            WHERE name LIKE ?
            ORDER BY usage_count DESC, name ASC
            LIMIT ?
        )";

        return database_.query<Tag>(sql, "%" + normalized + "%", limit);
    }

    // Get recently used tags
    std::vector<Tag> getRecentlyUsed(int limit = 5) {
        const char* sql = R"(
            SELECT DISTINCT t.* FROM tags t
            JOIN note_tags nt ON t.id = nt.tag_id
            ORDER BY nt.added_at DESC
            LIMIT ?
        )";

        return database_.query<Tag>(sql, limit);
    }

    // Get most popular tags
    std::vector<Tag> getMostPopular(int limit = 10) {
        const char* sql = "SELECT * FROM tags ORDER BY usage_count DESC LIMIT ?";
        return database_.query<Tag>(sql, limit);
    }

    // Get orphaned tags (0 notes)
    std::vector<Tag> getOrphanedTags() {
        const char* sql = "SELECT * FROM tags WHERE usage_count = 0 ORDER BY name ASC";
        return database_.query<Tag>(sql);
    }

    // Filter notes by tags (AND logic)
    std::vector<Note> filterNotesByTagsAND(const std::vector<int>& tag_ids) {
        if (tag_ids.empty()) {
            return {};
        }

        // Build dynamic SQL for N tags
        std::string sql = R"(
            SELECT n.* FROM notes n
            WHERE
        )";

        for (size_t i = 0; i < tag_ids.size(); ++i) {
            if (i > 0) sql += " AND ";
            sql += "EXISTS (SELECT 1 FROM note_tags WHERE note_id = n.id AND tag_id = ?)";
        }

        return database_.query<Note>(sql, tag_ids);
    }

    // Filter notes by tags (OR logic)
    std::vector<Note> filterNotesByTagsOR(const std::vector<int>& tag_ids) {
        if (tag_ids.empty()) {
            return {};
        }

        // Build IN clause
        std::string placeholders(tag_ids.size() * 2 - 1, '?');  // "?,?,?"
        for (size_t i = 1; i < tag_ids.size(); ++i) {
            placeholders[i * 2 - 1] = ',';
        }

        std::string sql = R"(
            SELECT DISTINCT n.* FROM notes n
            JOIN note_tags nt ON n.id = nt.note_id
            WHERE nt.tag_id IN ()" + placeholders + R"()
        )";

        return database_.query<Note>(sql, tag_ids);
    }
};
```

---

## 6. Non-Functional Requirements

### 6.1 Performance

**REQ-TAG-NFR-001: Tag Creation Speed**

- **Priority:** P0 (Must Have)
- **Requirement:** Create and assign tag to note in < 50ms
- **Measurement:** Profiling during testing
- **Rationale:** Must not interrupt typing flow

**REQ-TAG-NFR-002: Tag Autocomplete Latency**

- **Priority:** P0 (Must Have)
- **Requirement:** Autocomplete suggestions appear in < 100ms
- **Measurement:** UI responsiveness testing
- **Rationale:** Feels instant to user

**REQ-TAG-NFR-003: Tag Filter Performance**

- **Priority:** P1 (Should Have)
- **Requirement:** Filter 1000 notes by single tag in < 100ms
- **Measurement:** Profiling with large datasets
- **Rationale:** Smooth UI experience

**REQ-TAG-NFR-004: Bulk Tag Operations**

- **Priority:** P1 (Should Have)
- **Requirement:** Add tag to 100 notes in < 500ms
- **Measurement:** Profiling during batch operations
- **Rationale:** Acceptable for bulk operations

### 6.2 Scalability

**REQ-TAG-NFR-010: Maximum Tags**

- **Priority:** P1 (Should Have)
- **Requirement:** System supports up to 10,000 unique tags
- **Acceptance Criteria:**
  - Database indices maintain performance
  - Autocomplete remains responsive
  - Tag browser handles large lists (virtualization if needed)
- **Rationale:** Power users with years of notes

**REQ-TAG-NFR-011: Maximum Tags per Note**

- **Priority:** P0 (Must Have)
- **Requirement:** Each note limited to 50 tags
- **Acceptance Criteria:**
  - UI shows warning at 45 tags
  - Error at 50 tags (cannot add more)
  - Performance not degraded with 50 tags
- **Rationale:** Prevents abuse and performance issues

### 6.3 Usability

**REQ-TAG-NFR-020: Tag Discovery**

- **Priority:** P1 (Should Have)
- **Requirement:** New users can discover tagging feature within 1 minute
- **Acceptance Criteria:**
  - Tag input field prominently displayed in note editor
  - Placeholder text hints at functionality
  - Tooltip on first hover
  - Optional onboarding tour highlights tagging
- **Rationale:** Feature must be discoverable

**REQ-TAG-NFR-021: Error Messages**

- **Priority:** P0 (Must Have)
- **Requirement:** Clear, actionable error messages for tag operations
- **Acceptance Criteria:**
  - Invalid characters: "Tag names can only contain letters, numbers, spaces, hyphens, and underscores"
  - Too long: "Tag name must be 50 characters or less"
  - Duplicate: "A tag named 'mixing' already exists"
- **Rationale:** Reduces user frustration

---

## 7. Testing Requirements

### 7.1 Unit Tests

**REQ-TEST-TAG-001: Tag Normalization**

- Test case-insensitive uniqueness
- Test whitespace trimming
- Test multiple space collapsing
- Test invalid characters rejected
- Test length validation (0, 1, 50, 51 characters)

**REQ-TEST-TAG-002: Tag CRUD Operations**

- Create tag
- Rename tag
- Delete tag
- Merge tags (2 tags, 5 tags)
- Handle concurrent creates (same name from 2 threads)

**REQ-TEST-TAG-003: Tag-Note Associations**

- Add tag to note
- Remove tag from note
- Add duplicate tag (idempotent)
- Add 50 tags (limit)
- Add 51st tag (should fail)

**REQ-TEST-TAG-004: Tag Filtering**

- Filter by single tag
- Filter by multiple tags (AND logic)
- Filter by multiple tags (OR logic)
- Filter untagged notes
- Exclude tag (NOT logic)

**REQ-TEST-TAG-005: Tag Autocomplete**

- Fuzzy matching ("mix" → "mixing", "remix")
- Case-insensitive matching
- Limit to 10 results
- Recently used tags prioritized

### 7.2 Integration Tests

**REQ-TEST-TAG-010: Tag Import/Export**

- Export note with tags → Import → Verify tags preserved
- Export note with special chars in tags
- Import note with invalid tag names (sanitization)

**REQ-TEST-TAG-011: Tag UI Interactions**

- Click tag pill to filter
- Remove tag from note via "×" button
- Add tag via autocomplete
- Add multiple tags via comma-separated input
- Rename tag updates all note displays

### 7.3 Performance Tests

**REQ-TEST-TAG-020: Scalability**

- Create 10,000 tags
- Filter 10,000 notes by tag
- Autocomplete with 10,000 tags
- Bulk tag 1,000 notes
- Measure database query times

---

## 8. UI/UX Mockups

### 8.1 Tag Input in Note Editor

```
┌──────────────────────────────────────────────────┐
│  Note Editor                                      │
├──────────────────────────────────────────────────┤
│                                                   │
│  Tags: [#mixing ×] [#vocal ×] [#reference ×]    │
│        [Add tags...                          ]    │
│                                                   │
│  ─────────────────────────────────────────────   │
│                                                   │
│  Remember to add more reverb...                   │
│                                                   │
└──────────────────────────────────────────────────┘

When typing in "Add tags..." field:
┌──────────────────────────────────────────────────┐
│  Tags: [#mixing ×] [#vocal ×]                    │
│        [ref_____________________]                 │
│          ┌─────────────────────┐                 │
│          │ #reference          │ ← Match         │
│          │ #reverb             │ ← Match         │
│          │ #refinement         │ ← Match         │
│          │ ─────────────────── │                 │
│          │ Create: "ref"       │ ← New tag       │
│          └─────────────────────┘                 │
└──────────────────────────────────────────────────┘
```

### 8.2 Tag Browser in Manager Sidebar

```
┌─────────────────┐
│  Tags      [🔍] │
├─────────────────┤
│                 │
│ #mixing     (23)│
│ #vocal      (18)│
│ #reference  (15)│
│ #reverb     (12)│
│ #compression(9) │
│ #eq         (7) │
│ #automation (5) │
│ #mastering  (3) │
│ #ideas      (2) │
│ #todo       (1) │
│                 │
│ [+ New Tag]     │
│ [Clean Up...]   │
└─────────────────┘

Right-click menu:
┌─────────────────┐
│ Filter by Tag   │
│ Rename Tag...   │
│ Change Color... │
│ Merge Tags...   │
│ Delete Tag      │
└─────────────────┘
```

### 8.3 Tag Filter Active State

```
┌──────────────────────────────────────────────────┐
│  Notes                                      [×]   │
├──────────────────────────────────────────────────┤
│  Filtered by: #mixing #vocal               [AND▼]│
├──────────────────────────────────────────────────┤
│                                                   │
│  [Note 1: Vocal Compression Tips]                │
│  Tags: #mixing #vocal #compression               │
│  Modified: 2025-10-07                            │
│                                                   │
│  [Note 2: Lead Vocal EQ Settings]                │
│  Tags: #mixing #vocal #eq                        │
│  Modified: 2025-10-06                            │
│                                                   │
│  Showing 2 of 145 notes                          │
└──────────────────────────────────────────────────┘
```

---

## 9. Implementation Notes

### 9.1 Tag Color Generation Algorithm

```cpp
std::string generateTagColor(const std::string& tag_name) {
    // Use HSL color space for better perceptual distribution
    std::hash<std::string> hasher;
    size_t hash = hasher(tag_name);

    // Hue: Full spectrum (0-360)
    int hue = hash % 360;

    // Saturation: 60-80% (vibrant but not neon)
    int saturation = 60 + (hash % 20);

    // Lightness: 50-70% (readable on white background)
    int lightness = 50 + (hash % 20);

    // Convert HSL to RGB
    auto [r, g, b] = hslToRgb(hue, saturation, lightness);

    char color[8];
    snprintf(color, sizeof(color), "#%02X%02X%02X", r, g, b);
    return std::string(color);
}
```

### 9.2 Fuzzy Tag Matching

```cpp
int levenshteinDistance(const std::string& s1, const std::string& s2) {
    // Standard Levenshtein distance algorithm
    // Used for fuzzy matching in autocomplete
}

std::vector<Tag> fuzzySearchTags(const std::string& query, int limit = 10) {
    std::vector<std::pair<Tag, int>> scored_tags;

    for (const auto& tag : all_tags) {
        // Score based on:
        // 1. Prefix match (highest priority)
        // 2. Contains match
        // 3. Levenshtein distance

        int score = 0;
        if (tag.name.starts_with(query)) {
            score = 1000;  // Highest priority
        } else if (tag.name.find(query) != std::string::npos) {
            score = 500;   // Contains match
        } else {
            int distance = levenshteinDistance(tag.name, query);
            score = 100 - distance;  // Lower distance = higher score
        }

        // Boost score based on usage frequency
        score += tag.usage_count;

        scored_tags.push_back({tag, score});
    }

    // Sort by score descending
    std::sort(scored_tags.begin(), scored_tags.end(),
              [](const auto& a, const auto& b) { return a.second > b.second; });

    // Return top N
    std::vector<Tag> results;
    for (int i = 0; i < std::min(limit, (int)scored_tags.size()); ++i) {
        results.push_back(scored_tags[i].first);
    }
    return results;
}
```

---

## 10. Acceptance Criteria

### 10.1 V1 Success Criteria

**Must Have (P0):**

- ✅ Create, rename, delete tags
- ✅ Add/remove tags from notes (single and bulk)
- ✅ Tag autocomplete with fuzzy matching
- ✅ Filter notes by single tag
- ✅ Tag browser in Manager sidebar
- ✅ Tag pills display in note list and editor
- ✅ Tag normalization (case-insensitive uniqueness)
- ✅ Export/import preserves tags

**Should Have (P1):**

- ✅ Filter by multiple tags (AND/OR logic)
- ✅ Merge duplicate tags
- ✅ Recently used tags
- ✅ Tag color customization
- ✅ Untagged notes filter
- ✅ Orphaned tag cleanup

**Nice to Have (P2):**

- ✅ Tag cloud visualization
- ✅ Tag statistics
- ✅ Saved tag filters
- ✅ Tag picker dialog

### 10.2 V2 Enhancements

- Hierarchical tags (e.g., "project/mixing/vocal")
- Tag synonyms and aliases
- Auto-tagging based on content analysis (ML)
- Tag templates (preset collections)
- Tag sharing between users (cloud sync)
- Tag-based permissions (multi-user)
- Tag history/versioning
- Smart tag suggestions based on note content

---

## 10. Security Requirements

### 10.1 Database Security

**REQ-TAG-SEC-001: SQL Injection Prevention**

- **Priority:** P0 (Must Have)
- **Description:** All database queries must use parameterized statements to prevent SQL injection
- **Acceptance Criteria:**
  - No string concatenation for SQL queries with user input
  - Use `?` placeholders for all user-controlled values (tag names, IDs, etc.)
  - SQLite library handles parameter sanitization automatically
  - Code review checklist includes SQL injection check
  - Fuzz testing with malicious inputs: `'; DROP TABLE tags; --`, `" OR 1=1 --`
  - No database corruption or unauthorized data access possible
- **Rationale:** Prevent database corruption, data loss, and unauthorized access
- **Test Case:**

```cpp
// Test that malicious tag name doesn't execute SQL
std::string malicious_tag = "'; DROP TABLE tags; --";
auto result = tag_manager.getOrCreateTag(malicious_tag);
ASSERT_TRUE(result.isOk());
// Verify tags table still exists
ASSERT_TRUE(database.tableExists("tags"));
```

**REQ-TAG-SEC-002: Transaction Atomicity**

- **Priority:** P0 (Must Have)
- **Description:** Multi-step tag operations must be atomic (all-or-nothing)
- **Acceptance Criteria:**
  - Tag rename, merge, bulk operations wrapped in transactions
  - Use `BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK` appropriately
  - Database remains consistent even if plugin crashes mid-operation
  - Simulate crashes during operations (kill process, force exception)
  - No orphaned associations or corrupted usage counts
  - Foreign key constraints enforced (`ON DELETE CASCADE`)
- **Rationale:** Data integrity and consistency
- **Test Case:**

```cpp
// Test that crash during merge doesn't corrupt database
database.beginTransaction();
tag_manager.startMergeTags({tag1_id, tag2_id}, tag1_id);
simulateCrash();  // Force termination
// Restart and verify database is consistent
ASSERT_TRUE(database.isConsistent());
```

### 10.2 UI Security

**REQ-TAG-SEC-003: XSS Prevention in WebView**

- **Priority:** P0 (Must Have)
- **Description:** Tag names must be HTML-escaped when rendered in UI to prevent cross-site scripting
- **Acceptance Criteria:**
  - Use Preact's default escaping (never use `dangerouslySetInnerHTML` for tag names)
  - If rendering in C++ native UI, use platform HTML escaping APIs
  - Test with malicious inputs:
    - `<script>alert('xss')</script>`
    - `<img src=x onerror=alert(1)>`
    - `<iframe src="javascript:alert('xss')">`
  - No JavaScript execution from tag names
  - No DOM manipulation from tag names
- **Rationale:** Prevent UI compromise and malicious code execution
- **Test Case:**

```jsx
// Test that malicious tag doesn't execute JavaScript
const maliciousTag = "<script>alert('xss')</script>";
render(<TagPill tag={{ display_name: maliciousTag }} />);
// Verify script tag is escaped and displayed as text
expect(screen.getByText("<script>alert('xss')</script>")).toBeInTheDocument();
// Verify no alert was triggered
expect(window.alert).not.toHaveBeenCalled();
```

### 10.3 File System Security

**REQ-TAG-SEC-004: Path Traversal Prevention**

- **Priority:** P0 (Must Have)
- **Description:** Tag names used in filenames must be sanitized to prevent path traversal attacks
- **Acceptance Criteria:**
  - Remove path separators: `/`, `\`
  - Remove dangerous characters: `:`, `*`, `?`, `"`, `<`, `>`, `|`
  - Prevent relative paths: `.`, `..`
  - Validate export path is within designated export directory
  - Test with malicious inputs:
    - `../../../../../../etc/passwd`
    - `C:\Windows\System32\config`
    - `..\..\..\..\sensitive_file.txt`
  - Export files only created in designated folder (no escaping)
  - Use `std::filesystem::canonical()` to validate final path
- **Rationale:** Prevent filesystem access outside export directory
- **Test Case:**

```cpp
// Test that malicious tag name doesn't escape export directory
std::string malicious_tag = "../../../../../../etc/passwd";
std::filesystem::path export_dir = "/safe/export/folder";
auto filename = generateExportFilename(malicious_tag, export_dir);
auto canonical = std::filesystem::canonical(filename.parent_path());
// Verify file is inside export directory
ASSERT_TRUE(canonical.string().starts_with(export_dir.string()));
```

### 10.4 Resource Security

**REQ-TAG-SEC-005: Resource Exhaustion Prevention**

- **Priority:** P1 (Should Have)
- **Description:** Prevent abuse through rate limiting and resource caps
- **Acceptance Criteria:**
  - Max 100 tag creations per second (per user/session)
  - Max 50 characters per tag name (already enforced by validation)
  - Max 50 tags per note (already enforced)
  - Bulk operations limited to 1000 notes at a time
  - Rate limit error messages are user-friendly (not technical)
  - No crashes or hangs when limits exceeded
  - Limits logged but don't trigger telemetry spam
- **Rationale:** Prevent accidental or malicious resource exhaustion (DoS)
- **Test Case:**

```cpp
// Test that rapid tag creation is rate-limited
for (int i = 0; i < 200; i++) {
    auto result = tag_manager.getOrCreateTag("test_tag_" + std::to_string(i));
    if (i < 100) {
        ASSERT_TRUE(result.isOk());  // First 100 succeed
    } else {
        ASSERT_TRUE(result.isErr());  // Next 100 fail (rate limited)
    }
}
```

### 10.5 Privacy & Data Security

**REQ-TAG-SEC-006: Telemetry PII Prevention**

- **Priority:** P0 (Must Have)
- **Description:** Telemetry must never include personally identifiable information
- **Acceptance Criteria:**
  - Never send tag names, note content, project names, or user UUIDs
  - Only send aggregated counts, frequencies, and patterns
  - Automated CI tests scan telemetry events for PII patterns
  - Regex checks for common PII: email addresses, file paths, user names
  - Manual code review for all new telemetry events
  - If PII detected in production logs, immediate remediation + user notification
- **Rationale:** Privacy compliance (GDPR), user trust
- **Test Case:**

```cpp
// Test that telemetry never includes tag names
auto event = telemetry.createTagCreatedEvent("my-secret-tag");
auto json_str = event.dump();
// Verify tag name not in JSON
ASSERT_EQ(json_str.find("my-secret-tag"), std::string::npos);
// Verify only allowed fields present
ASSERT_TRUE(event.contains("tag_name_length"));  // OK (count)
ASSERT_FALSE(event.contains("tag_name"));        // FORBIDDEN
```

**REQ-TAG-SEC-007: Data Retention & Deletion**

- **Priority:** P1 (Should Have)
- **Description:** Support secure data deletion for user privacy
- **Acceptance Criteria:**
  - User can delete tags and all associations in single atomic operation
  - Cascade deletion enforced by foreign key constraints
  - No "soft delete" (data actually removed from database)
  - SQLite `VACUUM` command periodically reclaims space
  - Export functionality allows user to backup before deletion
  - No orphaned data in database after tag deletion
- **Rationale:** GDPR right to erasure, user control over data
- **Test Case:**

```cpp
// Test that tag deletion removes all traces
int tag_id = createTestTag("test_tag");
addTagToNote(note_id, tag_id);
tag_manager.deleteTag(tag_id);
// Verify tag gone
ASSERT_FALSE(database.tagExists(tag_id));
// Verify associations gone
ASSERT_EQ(database.getNoteTags(note_id).size(), 0);
```

### 10.6 Input Validation

**REQ-TAG-SEC-008: Comprehensive Input Validation**

- **Priority:** P0 (Must Have)
- **Description:** All user input must be validated before processing
- **Acceptance Criteria:**
  - Tag name length: 1-50 characters (enforce on frontend and backend)
  - Tag name characters: `[a-z0-9 _-]` after normalization
  - Leading/trailing whitespace trimmed
  - No reserved names: `all`, `none`, `untagged`
  - Validation occurs before database insertion
  - Clear error messages for invalid input
  - Frontend validation mirrors backend validation
- **Rationale:** Defense in depth, prevent malformed data
- **Test Case:**

```cpp
// Test that invalid tag names are rejected
ASSERT_TRUE(validateTag("valid-tag").isOk());
ASSERT_TRUE(validateTag("").isErr());              // Too short
ASSERT_TRUE(validateTag(std::string(51, 'x')).isErr());  // Too long
ASSERT_TRUE(validateTag("tag<script>").isErr());   // Invalid chars
ASSERT_TRUE(validateTag("all").isErr());           // Reserved name
```

### 10.7 Security Testing

**REQ-TAG-SEC-009: Security Test Suite**

- **Priority:** P1 (Should Have)
- **Description:** Comprehensive security tests in CI pipeline
- **Acceptance Criteria:**
  - SQL injection test suite (10+ test cases)
  - XSS test suite (10+ test cases)
  - Path traversal test suite (10+ test cases)
  - Fuzz testing with random/malicious inputs
  - Crash recovery testing (simulate crashes during operations)
  - Rate limiting tests
  - PII detection tests for telemetry
  - Tests run on every commit (CI/CD)
  - 100% pass rate required for release
- **Rationale:** Catch security issues before production
- **Implementation:**

```cpp
TEST_SUITE(SecurityTests) {
    TEST(SQLInjection_DropTable) { /* ... */ }
    TEST(SQLInjection_UnionSelect) { /* ... */ }
    TEST(XSS_ScriptTag) { /* ... */ }
    TEST(XSS_ImgTag) { /* ... */ }
    TEST(PathTraversal_DotDot) { /* ... */ }
    TEST(PathTraversal_AbsolutePath) { /* ... */ }
    TEST(RateLimit_TagCreation) { /* ... */ }
    TEST(PII_TagNameNotInTelemetry) { /* ... */ }
    TEST(CrashRecovery_MergeTags) { /* ... */ }
    TEST(CrashRecovery_BulkOperation) { /* ... */ }
}
```

### 10.8 Security Checklist

**Pre-Release Security Audit:**

- [ ] All SQL queries use parameterized statements
- [ ] All UI rendering uses proper escaping
- [ ] All export filenames sanitized
- [ ] Resource limits enforced (rate limiting, size caps)
- [ ] Transactions used for multi-step operations
- [ ] Telemetry PII tests pass
- [ ] Input validation on all user data
- [ ] Foreign key constraints enabled
- [ ] Security test suite passes (100%)
- [ ] Fuzz testing completed
- [ ] Code review by security-conscious peer
- [ ] Documentation includes security considerations

**Ongoing Security Maintenance:**

- [ ] Monitor telemetry for unusual patterns (mass tag creation, SQL errors)
- [ ] Update dependencies for security patches (SQLite, JSON library)
- [ ] Review new telemetry events for PII leakage
- [ ] Quarterly security review of codebase
- [ ] User-reported security issues prioritized

### 10.9 Incident Response

**REQ-TAG-SEC-010: Security Incident Response Plan**

- **Priority:** P2 (Nice to Have)
- **Description:** Defined process for handling security incidents
- **Acceptance Criteria:**
  - Document security contact email (<security@yourplugin.com>)
  - Incident response checklist:
    1. Assess severity (data loss? privacy breach? DoS?)
    2. Contain issue (disable feature if needed)
    3. Investigate root cause
    4. Develop fix
    5. Test fix thoroughly
    6. Deploy fix via update system
    7. Notify affected users (if privacy breach)
    8. Post-mortem and prevention plan
  - Security issues get P0 priority (fix within 48 hours)
  - Transparent communication with users
- **Rationale:** Minimize impact of security issues

---

## 11. Telemetry & Analytics

### 11.1 Purpose

Collect anonymous, privacy-first usage data to inform V2 feature development:

- Which tag features are most/least used?
- Do users need tag hierarchies or templates?
- Are autocomplete suggestions helpful?
- How do users organize their tags?

### 11.2 Privacy-First Principles

**REQ-TAG-TELEMETRY-001: User Consent**

- **Priority:** P0 (Must Have)
- **Description:** Respect user's tracking preference
- **Acceptance Criteria:**
  - Check `user.tracking_enabled` before sending any telemetry
  - No telemetry sent if user opted out
  - Setting synced with general plugin telemetry preference
  - Clear disclosure in settings: "Help improve tagging by sharing anonymous usage data"
- **Rationale:** User privacy and trust

**REQ-TAG-TELEMETRY-002: No PII Collected**

- **Priority:** P0 (Must Have)
- **Description:** Never collect personally identifiable information
- **Acceptance Criteria:**
  - DO NOT send: tag names, note content, project names, user UUIDs
  - DO send: counts, frequencies, patterns (aggregated)
  - All data is anonymous and cannot be tied to individual users
- **Rationale:** GDPR compliance and user trust

### 11.3 Telemetry Events

**Event 1: Tag Created**

```json
{
  "event": "tag_created",
  "timestamp": 1696723200,
  "properties": {
    "input_method": "typed|autocomplete|picker",  // How user created tag
    "autocomplete_rank": 3,                        // Position in autocomplete (if used)
    "tag_name_length": 12,                         // Number of characters
    "is_first_tag_for_user": false,               // User's first tag ever?
    "session_id": "abc123"                         // Group events in same session
  }
}
```

**Insights:**

- Are users typing tags manually or using autocomplete?
- Do users accept top autocomplete suggestions or scroll down?
- Are tag names short or long? (informs UI design)

**Event 2: Tag Applied to Note**

```json
{
  "event": "tag_applied",
  "timestamp": 1696723200,
  "properties": {
    "input_method": "typed|autocomplete|picker|bulk_operation",
    "note_tag_count": 5,                           // How many tags this note has now
    "is_new_tag": false,                          // Tag created in same action?
    "time_since_note_created_seconds": 120,       // Tag applied immediately or later?
    "session_id": "abc123"
  }
}
```

**Insights:**

- Do users tag notes immediately or retrospectively?
- What's the typical tag count per note?
- Are users creating new tags frequently or reusing existing?

**Event 3: Tag Filter Used**

```json
{
  "event": "tag_filter_applied",
  "timestamp": 1696723200,
  "properties": {
    "filter_type": "single|multi_and|multi_or|exclude|untagged",
    "tag_count": 2,                               // Number of tags in filter
    "result_count": 15,                           // Notes matching filter
    "filter_duration_seconds": 45,                // How long filter active
    "session_id": "abc123"
  }
}
```

**Insights:**

- Do users filter by single tag or multiple?
- Is AND or OR logic more common?
- Do users use exclude filters? (informs if NOT logic is valuable)
- Are users finding what they're looking for? (high result_count = good)

**Event 4: Tag Autocomplete Interaction**

```json
{
  "event": "autocomplete_shown",
  "timestamp": 1696723200,
  "properties": {
    "query_length": 3,                            // Characters typed before suggestions
    "suggestion_count": 7,                        // Suggestions shown
    "accepted": true,                             // Did user select a suggestion?
    "accepted_rank": 2,                           // Which suggestion (1-indexed)
    "time_to_decision_ms": 1200,                  // How long to choose
    "session_id": "abc123"
  }
}
```

**Insights:**

- Are suggestions appearing too early/late?
- Do users accept suggestions or ignore them?
- Are users accepting top suggestions or scrolling?
- Is fuzzy matching working? (low accepted_rank = good)

**Event 5: Tag Management Operations**

```json
{
  "event": "tag_operation",
  "timestamp": 1696723200,
  "properties": {
    "operation": "rename|merge|delete|change_color",
    "tag_usage_count": 23,                        // How many notes had this tag
    "merge_tag_count": 3,                         // If merging, how many tags merged
    "session_id": "abc123"
  }
}
```

**Insights:**

- How often do users need to rename/merge tags? (high = need better deduplication)
- Do users customize tag colors? (low = can simplify V2)
- Are users managing their tag library actively?

**Event 6: Tag Search**

```json
{
  "event": "tag_search",
  "timestamp": 1696723200,
  "properties": {
    "query_length": 8,                            // Length of search query
    "result_count": 4,                            // Tags matching search
    "filter_applied": true,                       // Did user click a result?
    "session_id": "abc123"
  }
}
```

**Insights:**

- Are users using tag search?
- Are searches successful (result_count > 0)?
- Does search lead to filtering actions?

**Event 7: Bulk Tag Operations**

```json
{
  "event": "bulk_tag_operation",
  "timestamp": 1696723200,
  "properties": {
    "operation": "add_tags|remove_tags",
    "note_count": 15,                             // Notes affected
    "tag_count": 3,                               // Tags applied/removed
    "session_id": "abc123"
  }
}
```

**Insights:**

- How often do users need bulk operations?
- Typical batch size?
- Is bulk tagging a common workflow?

**Event 8: Tag Browser Interaction**

```json
{
  "event": "tag_browser_view",
  "timestamp": 1696723200,
  "properties": {
    "total_tags": 47,                             // User's total tag count
    "view_mode": "list|cloud",                    // How they're viewing
    "orphaned_tag_count": 5,                      // Unused tags
    "most_used_tag_count": 23,                    // Highest usage
    "session_id": "abc123"
  }
}
```

**Insights:**

- How many tags do typical users have?
- Do users have many orphaned tags? (need cleanup tools)
- Is tag cloud view used?

**Event 9: Tag Statistics View**

```json
{
  "event": "tag_stats_viewed",
  "timestamp": 1696723200,
  "properties": {
    "cleanup_initiated": true,                    // Did user clean up orphaned tags?
    "tags_deleted": 3,                            // If cleanup happened
    "session_id": "abc123"
  }
}
```

**Insights:**

- Do users engage with statistics?
- Is cleanup feature used?

### 11.4 Aggregated Metrics

**Daily/Weekly Aggregations (sent to BigQuery):**

```json
{
  "metric": "tag_system_usage",
  "date": "2025-10-07",
  "properties": {
    "total_tags_created": 150,
    "total_tag_applications": 450,
    "total_tag_filters": 320,
    "avg_tags_per_note": 3.2,
    "avg_tags_per_user": 42,
    "autocomplete_acceptance_rate": 0.68,         // % of times accepted
    "single_tag_filter_pct": 0.75,                // vs multi-tag
    "and_logic_pct": 0.60,                        // vs OR logic
    "tag_rename_count": 12,
    "tag_merge_count": 5,
    "tag_delete_count": 8,
    "bulk_operation_count": 23,
    "color_customization_count": 7,
    "tag_cloud_view_count": 45,
    "orphaned_tag_cleanup_count": 8
  }
}
```

### 11.5 Implementation

**Telemetry Client Integration:**

```cpp
class TagTelemetry {
private:
    TelemetryClient* telemetry_client_;  // Shared with update system
    std::string session_id_;
    bool tracking_enabled_;

public:
    TagTelemetry(TelemetryClient* client)
        : telemetry_client_(client)
    {
        // Load tracking preference
        tracking_enabled_ = loadTrackingPreference();

        // Generate session ID for grouping events
        session_id_ = generateSessionId();
    }

    void trackTagCreated(const std::string& input_method,
                        int autocomplete_rank = -1,
                        int tag_name_length = 0,
                        bool is_first_tag = false)
    {
        if (!tracking_enabled_) return;

        nlohmann::json event;
        event["event"] = "tag_created";
        event["timestamp"] = std::time(nullptr);
        event["properties"]["input_method"] = input_method;
        event["properties"]["tag_name_length"] = tag_name_length;
        event["properties"]["is_first_tag_for_user"] = is_first_tag;
        event["properties"]["session_id"] = session_id_;

        if (autocomplete_rank >= 0) {
            event["properties"]["autocomplete_rank"] = autocomplete_rank;
        }

        telemetry_client_->sendEvent(event);
    }

    void trackTagApplied(const std::string& input_method,
                        int note_tag_count,
                        bool is_new_tag,
                        int64_t note_created_at)
    {
        if (!tracking_enabled_) return;

        nlohmann::json event;
        event["event"] = "tag_applied";
        event["timestamp"] = std::time(nullptr);
        event["properties"]["input_method"] = input_method;
        event["properties"]["note_tag_count"] = note_tag_count;
        event["properties"]["is_new_tag"] = is_new_tag;
        event["properties"]["time_since_note_created_seconds"] =
            std::time(nullptr) - note_created_at;
        event["properties"]["session_id"] = session_id_;

        telemetry_client_->sendEvent(event);
    }

    void trackTagFilter(const std::string& filter_type,
                       int tag_count,
                       int result_count,
                       int64_t filter_start_time)
    {
        if (!tracking_enabled_) return;

        nlohmann::json event;
        event["event"] = "tag_filter_applied";
        event["timestamp"] = std::time(nullptr);
        event["properties"]["filter_type"] = filter_type;
        event["properties"]["tag_count"] = tag_count;
        event["properties"]["result_count"] = result_count;
        event["properties"]["filter_duration_seconds"] =
            std::time(nullptr) - filter_start_time;
        event["properties"]["session_id"] = session_id_;

        telemetry_client_->sendEvent(event);
    }

    // Similar methods for other events...
};
```

**Usage in TagManager:**

```cpp
class TagManager {
private:
    TagTelemetry telemetry_;

public:
    Result<Tag> getOrCreateTag(const std::string& input,
                               const std::string& input_method = "typed",
                               int autocomplete_rank = -1)
    {
        std::string normalized = TagNormalizer::normalize(input);

        auto existing = database_.getTagByName(normalized);
        if (existing) {
            return Ok(*existing);
        }

        // Create new tag
        Tag tag;
        tag.name = normalized;
        tag.display_name = input;
        tag.color = TagNormalizer::generateColor(normalized);
        tag.created_at = std::time(nullptr);
        tag.modified_at = tag.created_at;

        database_.insert(tag);

        // Track telemetry
        bool is_first_tag = (database_.getTagCount() == 1);
        telemetry_.trackTagCreated(
            input_method,
            autocomplete_rank,
            input.length(),
            is_first_tag
        );

        return Ok(tag);
    }

    Result<void> addTagToNote(int note_id, const std::string& tag_name,
                             const std::string& input_method = "typed")
    {
        auto tag_result = getOrCreateTag(tag_name, input_method);
        if (tag_result.isErr()) {
            return Err(tag_result.error());
        }

        Tag tag = tag_result.value();
        bool is_new_tag = (tag.created_at == tag.modified_at);  // Just created

        if (database_.hasNoteTag(note_id, tag.id)) {
            return Ok();
        }

        database_.execute("INSERT INTO note_tags VALUES (?, ?, ?)",
                         note_id, tag.id, std::time(nullptr));

        database_.execute("UPDATE tags SET usage_count = usage_count + 1 WHERE id = ?",
                         tag.id);

        // Get note's current tag count and creation time
        auto note = database_.getNote(note_id);
        int tag_count = database_.getTagCountForNote(note_id);

        // Track telemetry
        telemetry_.trackTagApplied(
            input_method,
            tag_count,
            is_new_tag,
            note->created_at
        );

        return Ok();
    }
};
```

### 11.6 Analytics & Product Decisions

**Decision Matrix Based on Telemetry:**

| Metric | Threshold | Action for V2 |
|--------|-----------|---------------|
| `autocomplete_acceptance_rate < 0.5` | Users ignore suggestions | Improve fuzzy matching algorithm |
| `and_logic_pct > 0.8` | Users rarely use OR | Simplify UI, default to AND |
| `single_tag_filter_pct > 0.9` | Users rarely use multi-tag | Deprioritize advanced filtering UI |
| `avg_tags_per_note > 10` | Users heavily tag | Increase 50-tag limit |
| `tag_merge_count > 100/month` | Lots of duplicates | Add auto-deduplication on tag creation |
| `tag_cloud_view_count < 10/month` | Feature unused | Remove tag cloud in V2 |
| `bulk_operation_count > 500/month` | Common workflow | Improve bulk UI, add more options |
| `color_customization_count < 50/month` | Rarely customized | Simplify color picker or remove |
| `orphaned_tag_cleanup_count > 200/month` | Tags get stale | Add auto-cleanup suggestions |

**Example Product Decision Flow:**

```
Observed: autocomplete_acceptance_rate = 0.35 (low)
Investigation: Check accepted_rank distribution
Finding: 70% of acceptances are rank 4-7 (users scroll past top suggestions)
Hypothesis: Top suggestions are not relevant
Action: Improve ranking algorithm (boost recently used tags)
Deploy: Update to V1.1 with new algorithm
Measure: autocomplete_acceptance_rate increases to 0.62
Decision: Keep new algorithm, iterate further
```

### 11.7 Privacy & Data Retention

**REQ-TAG-TELEMETRY-010: Data Retention**

- **Priority:** P1 (Should Have)
- **Description:** Limit telemetry data retention
- **Acceptance Criteria:**
  - Raw events deleted after 90 days
  - Aggregated metrics retained for 2 years
  - User can request data deletion (GDPR right to erasure)
- **Rationale:** Privacy compliance, storage costs

**REQ-TAG-TELEMETRY-011: Data Export**

- **Priority:** P2 (Nice to Have)
- **Description:** Allow users to export their telemetry data
- **Acceptance Criteria:**
  - Setting in Manager: "Download My Usage Data"
  - Export as JSON file
  - Includes all events for that user (if trackable by session)
- **Rationale:** GDPR data portability

### 11.8 Dashboard & Reporting

**Analytics Dashboard (Internal, for Product Development):**

View in BigQuery or custom dashboard:

- **Tag Usage Trends:** Daily/weekly tag creation rates
- **Feature Adoption:** % of users using autocomplete, bulk ops, filtering
- **Power User Behavior:** Users with > 100 tags, advanced filtering patterns
- **Drop-off Points:** Where do users stop using tags?
- **A/B Test Results:** Compare tag UX variations

**Example Query (BigQuery SQL):**

```sql
-- What % of users accept autocomplete suggestions?
SELECT
  AVG(CASE WHEN accepted = true THEN 1 ELSE 0 END) as acceptance_rate,
  AVG(accepted_rank) as avg_rank_when_accepted,
  COUNT(*) as total_autocomplete_events
FROM tag_telemetry.autocomplete_events
WHERE date >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
```

### 11.9 Testing Telemetry

**REQ-TEST-TELEMETRY-001: Telemetry Integration Tests**

- Verify events sent when tracking enabled
- Verify NO events sent when tracking disabled
- Verify correct event structure (JSON schema validation)
- Verify session_id consistency within session

**REQ-TEST-TELEMETRY-002: Privacy Tests**

- Verify no PII in any telemetry event
- Verify tag names never sent
- Verify user UUIDs never sent (or properly anonymized)
- Automated checks in CI pipeline

---

## 12. Open Questions

1. **Should tags be project-scoped or global?**
   - Global: Same tag can be used across all projects
   - Project-scoped: Each project has its own tag namespace
   - **Decision:** Global for V1 (simpler), add project-scoping in V2 if needed

2. **Should we support nested/hierarchical tags?**
   - Example: "mixing/vocal/reverb" as a single tag with hierarchy
   - **Decision:** Flat tags for V1, defer hierarchy to V2

3. **Should we limit the number of tags system-wide?**
   - Concern: 10,000+ tags could slow down autocomplete
   - **Decision:** No hard limit, but optimize for 1,000 tags in V1

4. **How to handle tag migration when merging?**
   - Should we keep a history of merged tags?
   - **Decision:** No history in V1, just show confirmation dialog before merge

---

## 13. Document Revision History

| Version | Date       | Author | Changes                                    |
|---------|------------|--------|--------------------------------------------|
| 1.0     | 2025-10-07 | Team   | Initial requirements document              |
| 1.1     | 2025-10-07 | Team   | Added telemetry & analytics section (§11)  |

---

**Next Steps:**

1. Review and approve requirements
2. Implement Tag data model (SQLite schema)
3. Implement TagManager class with CRUD operations
4. Implement tag autocomplete in note editor
5. Implement tag browser in Manager window
6. Implement tag filtering
7. Add tag preservation to Import/Export system
8. Write comprehensive tests (unit, integration, performance)
