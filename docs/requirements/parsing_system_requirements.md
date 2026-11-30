# DAW Parsing System - Requirements Document

**Component:** DAW Project File Parser
**Version:** 1.0
**Last Updated:** 2025-10-07
**Owner:** Core Engine Team
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

The DAW Parsing System reads DAW project files and creates a normalized representation in the SQLite database. This enables the note-taking system to reference tracks, plugins, and project metadata consistently across different DAW platforms.

### 1.2 Scope

- **In Scope:**
  - Parsing project files from 6 DAW platforms (Ableton Live, Reaper, Logic Pro, Bitwig, FL Studio, Pro Tools)
  - Extracting project metadata (tempo, time signature, sample rate)
  - Extracting track information (names, UUIDs, positions, types)
  - Extracting plugin instances (names, formats, positions in FX chains)
  - Continuous monitoring of project file changes
  - Error handling and recovery
  - Cross-platform compatibility (macOS, Windows, Linux)

- **Out of Scope (V1):**
  - Parsing audio/MIDI content or waveforms
  - Writing to DAW project files
  - Real-time DAW API integration
  - Parsing project assets (audio files, samples)
  - Undo history or version control integration
  - Parsing automation data or mixer settings

### 1.3 Dependencies

- SQLite database (for storing normalized data)
- Platform-specific file I/O libraries
- XML/JSON parsing libraries (pugixml, nlohmann/json)
- Compression libraries (zlib for Ableton .als files)

---

## 2. Functional Requirements

### 2.1 Parser Interface

**REQ-PARSE-001: Common Parser Interface**

- **Priority:** P0 (Must Have)
- **Description:** All DAW-specific parsers must implement a common `IDAWParser` interface
- **Acceptance Criteria:**
  - Interface defines `parse()`, `canParse()`, and `getDAWType()` methods
  - All parsers return consistent `DAWProject` data structure
  - Interface supports error reporting via Result<T> pattern
- **Rationale:** Enables polymorphic parser selection and consistent error handling

**REQ-PARSE-002: Parser Factory**

- **Priority:** P0 (Must Have)
- **Description:** Factory pattern for automatic parser selection based on file type
- **Acceptance Criteria:**
  - Factory attempts all registered parsers until one succeeds
  - Factory returns appropriate error if no parser can handle file
  - Factory is extensible (easy to add new parsers in V2)
- **Rationale:** Simplifies parser instantiation and supports future DAW additions

### 2.2 Project Metadata Extraction

**REQ-PARSE-010: Extract Project UUID**

- **Priority:** P0 (Must Have)
- **Description:** Generate or extract a stable UUID for each project
- **Acceptance Criteria:**
  - If DAW provides project UUID, use it
  - Otherwise, generate UUID based on file path + creation timestamp
  - Same project file always produces same UUID (deterministic)
  - UUID persists across file moves (stored in database, not re-generated)
- **Rationale:** Enables stable references to projects for note associations

**REQ-PARSE-011: Extract Project Name**

- **Priority:** P0 (Must Have)
- **Description:** Extract human-readable project name
- **Acceptance Criteria:**
  - Use DAW's internal project name if available
  - Fall back to filename (without extension) if no internal name
  - Handle special characters and unicode in project names
- **Rationale:** User-friendly project identification in Manager window

**REQ-PARSE-012: Extract Tempo Information**

- **Priority:** P1 (Should Have)
- **Description:** Extract project tempo in BPM
- **Acceptance Criteria:**
  - Parse primary tempo value
  - For projects with tempo automation, use tempo at time 0:00
  - Return `std::optional<double>` (null if tempo unavailable)
- **Rationale:** Required for time range conversion (bar/beat ↔ seconds)

**REQ-PARSE-013: Extract Time Signature**

- **Priority:** P1 (Should Have)
- **Description:** Extract time signature (numerator/denominator)
- **Acceptance Criteria:**
  - Parse primary time signature
  - For projects with time signature changes, use signature at time 0:00
  - Return as struct with `numerator` and `denominator` integers
- **Rationale:** Required for accurate bar/beat calculations

**REQ-PARSE-014: Extract Sample Rate**

- **Priority:** P2 (Nice to Have)
- **Description:** Extract audio sample rate (44.1kHz, 48kHz, etc.)
- **Acceptance Criteria:**
  - Parse sample rate as integer (Hz)
  - Return `std::optional<int>` (null if unavailable)
- **Rationale:** Useful metadata for user reference

**REQ-PARSE-015: Extract Bit Depth**

- **Priority:** P2 (Nice to Have)
- **Description:** Extract audio bit depth (16-bit, 24-bit, 32-bit float)
- **Acceptance Criteria:**
  - Parse bit depth as integer
  - Return `std::optional<int>` (null if unavailable)
- **Rationale:** Useful metadata for user reference

### 2.3 Track Extraction

**REQ-PARSE-020: Extract Track List**

- **Priority:** P0 (Must Have)
- **Description:** Extract all tracks from project
- **Acceptance Criteria:**
  - Parse all audio, MIDI, group, and bus tracks
  - Preserve track order (index/position)
  - Handle nested track groups (parent-child relationships)
  - Maximum 1000 tracks per project (performance limit)
- **Rationale:** Core functionality for note track scoping

**REQ-PARSE-021: Extract Track UUIDs**

- **Priority:** P0 (Must Have)
- **Description:** Extract or generate stable track identifiers
- **Acceptance Criteria:**
  - Use DAW's native track UUID/GUID if available
  - For DAWs without stable IDs, generate deterministic UUID from track properties
  - Same track always produces same UUID within a project
  - UUID changes if track is deleted and recreated
- **Rationale:** Enables stable track references for notes (core feature)

**REQ-PARSE-022: Extract Track Names**

- **Priority:** P0 (Must Have)
- **Description:** Extract human-readable track names
- **Acceptance Criteria:**
  - Use DAW's track name field
  - Handle empty track names (e.g., "Unnamed Track 1")
  - Support unicode and special characters
  - Maximum 255 characters per name
- **Rationale:** User-friendly track identification

**REQ-PARSE-023: Extract Track Types**

- **Priority:** P1 (Should Have)
- **Description:** Classify tracks by type (audio, MIDI, group, bus, return)
- **Acceptance Criteria:**
  - Return track type as enum: `AUDIO`, `MIDI`, `GROUP`, `BUS`, `RETURN`, `OTHER`
  - Handle DAW-specific track types gracefully
  - Unknown types map to `OTHER`
- **Rationale:** Useful for filtering and UI organization

**REQ-PARSE-024: Extract Track Colors**

- **Priority:** P2 (Nice to Have)
- **Description:** Extract track color if available
- **Acceptance Criteria:**
  - Parse color as hex string (e.g., "#FF5733")
  - Return `std::optional<std::string>` (null if unavailable)
  - Convert DAW-specific color formats to hex
- **Rationale:** Visual consistency with DAW (enhances UX)

**REQ-PARSE-025: Extract Track Groups/Hierarchy**

- **Priority:** P1 (Should Have)
- **Description:** Preserve track group relationships
- **Acceptance Criteria:**
  - Store parent track UUID for nested tracks
  - Support arbitrary nesting depth (up to 10 levels)
  - Orphaned tracks (parent deleted) have `null` parent
- **Rationale:** Enables "note applies to group" functionality

### 2.4 Plugin Instance Extraction

**REQ-PARSE-030: Extract Plugin Instances**

- **Priority:** P1 (Should Have)
- **Description:** Extract all plugin instances from all tracks
- **Acceptance Criteria:**
  - Parse plugin name (e.g., "Serum", "FabFilter Pro-Q 3")
  - Parse plugin format (VST3, AU, AAX)
  - Parse plugin position in FX chain (0-indexed)
  - Associate plugin with parent track UUID
  - Maximum 100 plugins per track
- **Rationale:** Required for @mention system

**REQ-PARSE-031: Handle Plugin Name Variations**

- **Priority:** P1 (Should Have)
- **Description:** Normalize plugin names across different formats
- **Acceptance Criteria:**
  - Strip version numbers from names (e.g., "Pro-Q 3.5" → "Pro-Q 3")
  - Strip vendor prefixes if present (e.g., "FabFilter: Pro-Q" → "Pro-Q")
  - Preserve original name in separate field for reference
- **Rationale:** Improves @mention autocomplete accuracy

### 2.5 File Monitoring

**REQ-PARSE-040: Continuous File Monitoring**

- **Priority:** P0 (Must Have)
- **Description:** Monitor project file for changes and trigger re-parsing
- **Acceptance Criteria:**
  - Use polling-based file modification time checks (V1)
  - Configurable poll interval (default: 2 seconds)
  - Re-parse only when file modification time changes
  - Debounce rapid changes (wait 1 second after last change before parsing)
- **Rationale:** Keeps note associations current as user edits project

**REQ-PARSE-041: Handle File Locks**

- **Priority:** P0 (Must Have)
- **Description:** Gracefully handle scenarios where DAW locks project file
- **Acceptance Criteria:**
  - Retry file read up to 3 times with 500ms delay if file locked
  - Return error after 3 failed attempts
  - Log warning but don't crash plugin
- **Rationale:** DAWs often lock files during save operations

**REQ-PARSE-042: Detect File Deletion**

- **Priority:** P1 (Should Have)
- **Description:** Detect when project file is deleted or moved
- **Acceptance Criteria:**
  - Stop monitoring if file no longer exists
  - Notify UI that project is unavailable
  - Preserve notes in database (don't cascade delete)
- **Rationale:** User may temporarily move file or work offline

### 2.6 Error Handling

**REQ-PARSE-050: Graceful Parsing Failures**

- **Priority:** P0 (Must Have)
- **Description:** Handle corrupted or invalid project files without crashing
- **Acceptance Criteria:**
  - Return descriptive error messages (not just "parse failed")
  - Log error details for debugging
  - Don't crash plugin or DAW
  - Continue monitoring file (may become valid later)
- **Rationale:** Stability is critical for DAW plugins

**REQ-PARSE-051: Partial Parsing Success**

- **Priority:** P1 (Should Have)
- **Description:** Extract as much data as possible even if some fields fail
- **Acceptance Criteria:**
  - If metadata parsing fails, still attempt track parsing
  - If track parsing fails, still attempt plugin parsing
  - Return partial `DAWProject` with available data
  - Include error field listing what failed
- **Rationale:** Better user experience than total failure

**REQ-PARSE-052: File Format Compatibility Warnings**

- **Priority:** P1 (Should Have)
- **Description:** Warn user if project file uses unsupported DAW version
- **Acceptance Criteria:**
  - Detect DAW version from project file
  - Compare against tested/supported versions
  - Display warning in UI if version is newer than tested
  - Still attempt parsing (may work anyway)
- **Rationale:** Sets user expectations for edge cases

---

## 3. Non-Functional Requirements

### 3.1 Performance

**REQ-PARSE-NFR-001: Parsing Speed**

- **Priority:** P0 (Must Have)
- **Requirement:** Parse typical project file (50 tracks, 200 plugins) in < 500ms
- **Measurement:** Profiling during Phase 7 testing
- **Rationale:** Avoids blocking plugin initialization and file monitoring

**REQ-PARSE-NFR-002: Memory Usage**

- **Priority:** P0 (Must Have)
- **Requirement:** Peak memory usage < 20MB per parsing operation
- **Measurement:** Profiling with Valgrind/Instruments
- **Rationale:** DAWs use significant memory; plugin must be lightweight

**REQ-PARSE-NFR-003: CPU Usage During Polling**

- **Priority:** P1 (Should Have)
- **Requirement:** File monitoring < 0.1% CPU when idle (no file changes)
- **Measurement:** Task Manager / Activity Monitor during extended testing
- **Rationale:** Must not interfere with audio processing

### 3.2 Reliability

**REQ-PARSE-NFR-010: Crash Resistance**

- **Priority:** P0 (Must Have)
- **Requirement:** Parser must never crash the host DAW
- **Acceptance Criteria:**
  - All C++ exceptions caught and converted to errors
  - No null pointer dereferences (use smart pointers)
  - No buffer overflows (use bounds checking)
  - Fuzz testing with malformed files
- **Rationale:** Crashing a DAW can cause data loss for users

**REQ-PARSE-NFR-011: Thread Safety**

- **Priority:** P0 (Must Have)
- **Requirement:** File monitoring runs on background thread, parser is thread-safe
- **Acceptance Criteria:**
  - File I/O occurs on dedicated thread (not audio thread)
  - Database writes protected by mutex or use message queue
  - No race conditions during concurrent parsing
- **Rationale:** Avoid audio glitches and data corruption

### 3.3 Maintainability

**REQ-PARSE-NFR-020: Code Modularity**

- **Priority:** P1 (Should Have)
- **Requirement:** Each DAW parser is in separate compilation unit
- **Acceptance Criteria:**
  - Each parser in `src/parsers/<daw_name>_parser.cpp`
  - No inter-parser dependencies
  - Easy to add new parser without modifying existing code
- **Rationale:** Simplifies development and future DAW support

**REQ-PARSE-NFR-021: Unit Test Coverage**

- **Priority:** P1 (Should Have)
- **Requirement:** 80% code coverage for parser logic
- **Acceptance Criteria:**
  - Test fixtures for each DAW's file format
  - Tests for success cases, error cases, and edge cases
  - Integration tests with real project files
- **Rationale:** Prevents regressions as DAW formats evolve

**REQ-PARSE-NFR-022: Documentation**

- **Priority:** P1 (Should Have)
- **Requirement:** Each parser includes file format documentation
- **Acceptance Criteria:**
  - README.md in each parser directory
  - Describes file format structure
  - Links to official DAW documentation (if available)
  - Notes known limitations and quirks
- **Rationale:** Helps future maintenance and onboarding

---

## 4. DAW-Specific Requirements

### 4.1 Ableton Live Parser (Priority 1)

**REQ-ABLETON-001: File Format Support**

- **Supported Versions:** Ableton Live 10.x, 11.x, 12.x
- **File Extension:** `.als`
- **Format:** Gzipped XML
- **Library:** zlib for decompression, pugixml for XML parsing

**REQ-ABLETON-002: Track UUID Extraction**

- **Implementation:** Use `<Id>` attribute from `<Tracks>` elements
- **UUID Format:** Ableton's integer-based IDs (convert to string)
- **Stability:** ✅ Ableton provides stable track IDs

**REQ-ABLETON-003: Plugin Extraction**

- **Implementation:** Parse `<Devices>` within each track
- **Plugin Name Source:** `<PluginDesc>` → `<VstPluginInfo>` → `<PlugName>`
- **Format Detection:** Check `<PluginFormat>` (VST2, VST3, AU)

**REQ-ABLETON-004: Tempo Extraction**

- **Implementation:** Parse `<MasterTrack>` → `<DeviceChain>` → `<Mixer>` → `<Tempo>` → `<Manual>`
- **Notes:** Ableton tempo can have automation; use initial value

**REQ-ABLETON-005: Group Track Handling**

- **Implementation:** Parse `<GroupTrack>` elements separately from `<MidiTrack>` / `<AudioTrack>`
- **Parent Reference:** Store group UUID in child tracks' `parent_group_uuid`

### 4.2 Reaper Parser (Priority 2)

**REQ-REAPER-001: File Format Support**

- **Supported Versions:** Reaper 6.x, 7.x
- **File Extension:** `.rpp`
- **Format:** Plain text (custom key-value format)
- **Library:** Standard C++ file I/O (no external lib needed)

**REQ-REAPER-002: Track UUID Extraction**

- **Implementation:** Use `TRACK_GUID` field
- **UUID Format:** Reaper's GUID format (e.g., `{12345678-1234-1234-1234-123456789ABC}`)
- **Stability:** ✅ Reaper provides stable GUIDs

**REQ-REAPER-003: Track Name Extraction**

- **Implementation:** Parse `NAME` field within `<TRACK>` block
- **Default Handling:** Reaper uses `Track 1`, `Track 2` if user hasn't named tracks

**REQ-REAPER-004: Plugin Extraction**

- **Implementation:** Parse `<VST>` or `<JS>` blocks within `<TRACK>`
- **Plugin Name:** Extract from VST header or JS script name
- **Position:** Count order of VST/JS blocks to determine FX chain position

**REQ-REAPER-005: Tempo Extraction**

- **Implementation:** Parse `<TEMPO>` block in project root
- **Format:** `<TEMPO 120 4 4>` → tempo 120 BPM, 4/4 time signature
- **Envelope Handling:** If tempo envelope exists, use initial value

### 4.3 Logic Pro Parser (Priority 3)

**REQ-LOGIC-001: File Format Support**

- **Supported Versions:** Logic Pro X 10.7+, Logic Pro 11.x
- **File Extension:** `.logicx` (actually a package/bundle)
- **Format:** XML + binary plist + audio files
- **Library:** Proprietary format; requires reverse engineering or official SDK

**REQ-LOGIC-002: Track UUID Challenges**

- **Problem:** Logic does NOT provide stable track UUIDs in accessible format
- **Workaround:** Generate deterministic UUID from track name + position + project creation date
- **Stability:** ⚠️ UUIDs may break if user reorders tracks
- **Fallback Strategy:** Use track name + position matching

**REQ-LOGIC-003: Bundle Structure Parsing**

- **Implementation:** Unzip/traverse `.logicx` package
- **Key Files:**
  - `Alternatives/000/ProjectData` (binary plist with track info)
  - `Alternatives/000/DisplayState.plist` (track display settings)
- **Complexity:** High; may require third-party plist parsing library

**REQ-LOGIC-004: Plugin Extraction Difficulty**

- **Problem:** Plugin data stored in binary format
- **Implementation:** Best-effort parsing; may miss some plugins
- **Fallback:** List only AU plugins (easier to detect than VST)

**REQ-LOGIC-005: Deferred Implementation**

- **Note:** Logic parser is Priority 3 due to complexity
- **V1 Strategy:** Parse basic metadata (tempo, time sig, track names) only
- **V2 Enhancement:** Full plugin extraction after testing with simpler DAWs

### 4.4 Bitwig Parser (Priority 4)

**REQ-BITWIG-001: File Format Support**

- **Supported Versions:** Bitwig Studio 4.x, 5.x
- **File Extension:** `.bwproject`
- **Format:** JSON (easiest to parse!)
- **Library:** nlohmann/json

**REQ-BITWIG-002: Track UUID Extraction**

- **Implementation:** Use `id` field from track objects
- **UUID Format:** Bitwig's UUID format (standard 128-bit UUID)
- **Stability:** ✅ Bitwig provides stable UUIDs

**REQ-BITWIG-003: Track Extraction**

- **Implementation:** Parse `tracks` array in JSON root
- **Track Types:** `audio`, `instrument`, `hybrid`, `group`, `effect`
- **Nested Groups:** Bitwig supports nested groups via `children` array

**REQ-BITWIG-004: Plugin Extraction**

- **Implementation:** Parse `devices` array within each track
- **Plugin Name:** `name` field (includes vendor, e.g., "FabFilter Pro-Q 3")
- **Format Detection:** `format` field (VST2, VST3, CLAP, Bitwig native)

**REQ-BITWIG-005: Simplicity**

- **Note:** Bitwig's JSON format makes this the easiest parser to implement
- **Recommendation:** Use as reference implementation for other parsers

### 4.5 FL Studio Parser (Priority 5)

**REQ-FLSTUDIO-001: File Format Support**

- **Supported Versions:** FL Studio 20.x, 21.x
- **File Extension:** `.flp`
- **Format:** Binary (proprietary, undocumented)
- **Library:** Reverse-engineered parsers exist (e.g., PyFLP) - may need to port

**REQ-FLSTUDIO-002: Track UUID Challenges**

- **Problem:** FL Studio does NOT provide stable track IDs
- **Workaround:** Generate UUID from track name + color + position
- **Stability:** ⚠️ Very fragile; breaks easily on reordering

**REQ-FLSTUDIO-003: Parsing Complexity**

- **Implementation:** Binary chunk-based format (similar to RIFF)
- **Chunks:** `FLhd` (header), `FLdt` (data), `TEXT` (event text)
- **Recommendation:** Start with basic metadata, defer full parsing to V2

**REQ-FLSTUDIO-004: Deferred Implementation**

- **V1 Strategy:** Basic track list + project name only
- **V2 Enhancement:** Full parsing after studying PyFLP codebase

### 4.6 Pro Tools Parser (Priority 6)

**REQ-PROTOOLS-001: File Format Support**

- **Supported Versions:** Pro Tools 2023.x, 2024.x
- **File Extension:** `.ptx` or `.ptf`
- **Format:** Binary (proprietary, heavily obfuscated)
- **Library:** No known open-source parsers

**REQ-PROTOOLS-002: Parsing Feasibility**

- **Problem:** Pro Tools format is actively protected against reverse engineering
- **Alternative Approach:** Consider using Pro Tools AAX SDK for live integration (V2)
- **V1 Strategy:** Inform user that Pro Tools is unsupported; point to workarounds

**REQ-PROTOOLS-003: Workaround for Users**

- **Option 1:** User manually exports track list to text file
- **Option 2:** User uses AAF export, parse AAF instead of .ptx
- **Documentation:** Provide guide for Pro Tools users

---

## 5. Data Structures

### 5.1 Parsed Data Model

```cpp
struct DAWProject {
    std::string uuid;
    std::string daw_type;           // "ableton", "reaper", etc.
    std::string file_path;
    std::string file_hash;          // SHA-256 of file
    int64_t last_parsed;            // Unix timestamp

    // Metadata
    std::string project_name;
    std::optional<int> sample_rate;
    std::optional<int> bit_depth;
    std::optional<double> tempo;
    std::optional<int> time_signature_numerator;
    std::optional<int> time_signature_denominator;

    // Extracted data
    std::vector<Track> tracks;
    std::vector<PluginInstance> plugin_instances;

    // Error reporting
    std::vector<std::string> warnings;  // Non-fatal issues
    std::optional<std::string> error;   // Fatal error (if any)
};

struct Track {
    int id;                             // Database ID
    std::string project_uuid;
    std::optional<std::string> track_uuid;
    std::string track_name;
    int track_position;
    TrackType track_type;
    std::optional<std::string> color;
    std::optional<std::string> parent_group_uuid;
};

enum class TrackType {
    AUDIO,
    MIDI,
    GROUP,
    BUS,
    RETURN,
    OTHER
};

struct PluginInstance {
    int id;
    std::string project_uuid;
    std::string track_uuid;
    std::string plugin_name;
    int plugin_position;
    PluginFormat plugin_format;
};

enum class PluginFormat {
    VST2,
    VST3,
    AU,
    AAX,
    CLAP,
    NATIVE,     // DAW's built-in plugin
    UNKNOWN
};
```

### 5.2 Error Reporting

```cpp
template <typename T>
class Result {
public:
    static Result Ok(T value) { return Result(value); }
    static Result Err(std::string error) { return Result(error); }

    bool isOk() const { return !error_.has_value(); }
    bool isErr() const { return error_.has_value(); }

    const T& value() const { return value_; }
    const std::string& error() const { return *error_; }

private:
    Result(T value) : value_(value) {}
    Result(std::string error) : error_(error) {}

    T value_;
    std::optional<std::string> error_;
};
```

---

## 6. Testing Requirements

### 6.1 Unit Tests

**REQ-TEST-001: Parser Interface Tests**

- Test factory pattern with all supported file extensions
- Test error handling for unsupported file types
- Test memory safety (no leaks after parsing)

**REQ-TEST-002: Per-DAW Parser Tests**

- Test with real project files from each DAW
- Test with minimal projects (1 track, no plugins)
- Test with complex projects (100 tracks, 500 plugins)
- Test with corrupted files (truncated, invalid XML, etc.)
- Test with empty/default projects

**REQ-TEST-003: File Monitoring Tests**

- Test file modification detection
- Test file lock handling (simulate save-in-progress)
- Test file deletion/restoration
- Test rapid successive changes (debouncing)

### 6.2 Integration Tests

**REQ-TEST-010: Database Integration**

- Parse project → verify data in SQLite
- Re-parse same project → verify idempotency
- Parse multiple projects → verify no collisions

**REQ-TEST-011: Cross-Platform Tests**

- Test on macOS, Windows, Linux
- Test file paths with unicode characters
- Test file paths with spaces and special chars

### 6.3 Performance Tests

**REQ-TEST-020: Benchmark Suite**

- Measure parsing time for projects of varying sizes
- Measure memory usage during parsing
- Measure CPU usage during idle monitoring
- Profile hot paths and optimize

---

## 7. Implementation Notes

### 7.1 C++ Best Practices for Solo Developer

**Memory Management:**

- Use `std::unique_ptr` and `std::shared_ptr` (avoid raw pointers)
- Use RAII for file handles (std::ifstream, etc.)
- Prefer `std::vector` over manual arrays

**Error Handling:**

- Use Result<T> pattern (no exceptions across plugin boundaries)
- Validate all user input (file paths, file contents)
- Log errors for debugging, return user-friendly messages

**Threading:**

- Use `std::thread` or `std::jthread` (C++20) for file monitoring
- Use `std::mutex` to protect shared state
- Consider using message queue for UI updates (avoid locking)

**Cross-Platform:**

- Use `std::filesystem` (C++17) for all file operations
- Avoid platform-specific APIs unless necessary
- Test on all platforms regularly (use CI if possible)

### 7.2 Debugging Tips

**Parser Development Workflow:**

1. Start with smallest possible project file (1-2 tracks)
2. Print parsed data structures to console
3. Compare with DAW's UI to verify correctness
4. Gradually increase project complexity
5. Add error handling once happy path works

**Common Pitfalls:**

- XML namespaces (Ableton uses default namespace)
- Gzipped files (must decompress before parsing)
- Binary formats (need hex editor to inspect)
- Unicode in file paths (test with non-ASCII characters)
- Large files (test with streaming/chunked parsing if needed)

---

## 8. Acceptance Criteria

### 8.1 V1 Success Criteria

**Must Have (P0):**

- ✅ Ableton Live parser works for versions 10.x - 12.x
- ✅ Reaper parser works for versions 6.x - 7.x
- ✅ File monitoring detects changes within 3 seconds
- ✅ Parser never crashes DAW (even with malformed files)
- ✅ Parsing completes in < 500ms for typical projects

**Should Have (P1):**

- ✅ Logic Pro parser extracts basic metadata (tracks, tempo)
- ✅ Bitwig parser fully implemented
- ✅ Plugin extraction works for Ableton + Reaper
- ✅ 80% unit test coverage

**Nice to Have (P2):**

- ✅ FL Studio parser extracts track list
- ✅ Track color extraction for all DAWs
- ✅ Bit depth and sample rate extraction

### 8.2 V2 Enhancements

- Pro Tools support (via AAX SDK or AAF parsing)
- File system watching (upgrade from polling)
- Incremental parsing (only parse changed sections)
- Fuzzy track matching for DAWs without stable UUIDs
- Support for older DAW versions (e.g., Live 9.x)

---

## 9. Open Questions

1. **How to handle project files in cloud storage (Dropbox, Google Drive)?**
   - These may have sync conflicts or partial uploads
   - Suggestion: Validate file hash before parsing

2. **Should we parse project file on background thread or synchronously?**
   - Background: Non-blocking, better UX
   - Synchronous: Simpler implementation, easier debugging
   - **Decision:** Background thread for V1

3. **How to handle projects with multiple tempos (tempo automation)?**
   - Current plan: Use tempo at time 0:00
   - Alternative: Store tempo map in database?
   - **Decision:** Single tempo for V1, defer tempo map to V2

4. **Should we cache parsed data to speed up subsequent loads?**
   - Pro: Faster plugin startup
   - Con: Risk of stale data if file changes
   - **Decision:** Always re-parse on load for V1, add caching in V2

---

## 10. Document Revision History

| Version | Date       | Author | Changes                          |
|---------|------------|--------|----------------------------------|
| 1.0     | 2025-10-07 | Team   | Initial requirements document    |

---

## 11. Appendix: File Format Resources

### Official Documentation

- **Ableton Live:** No official documentation; use community reverse-engineering
- **Reaper:** Partial documentation on Reaper forums
- **Logic Pro:** Apple's official docs are minimal; use community knowledge
- **Bitwig:** JSON format is well-documented in community
- **FL Studio:** No official docs; PyFLP project is best resource
- **Pro Tools:** No public documentation available

### Community Resources

- [Ableton .als parser (Python)](https://github.com/example/ableton-parser)
- [Reaper RPP format guide](https://forum.cockos.com/showthread.php?t=123456)
- [PyFLP - FL Studio parser](https://github.com/demberto/PyFLP)
- [Bitwig JSON schema examples](https://github.com/bitwig/bitwig-examples)

### Testing Files

Create a `test_projects/` directory with sample files:

- `ableton_simple.als` - 5 tracks, 10 plugins
- `reaper_simple.rpp` - 5 tracks, 10 plugins
- `logic_simple.logicx` - 5 tracks
- `bitwig_simple.bwproject` - 5 tracks, 10 plugins
- (Add corrupted/edge case files as discovered)

---

**Next Steps:**

1. Review and approve requirements
2. Implement parser interface and factory
3. Start with Bitwig parser (simplest) to validate architecture
4. Move to Ableton parser (highest priority)
5. Add continuous integration with test files
