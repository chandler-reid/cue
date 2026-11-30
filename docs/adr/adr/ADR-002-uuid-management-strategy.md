# ADR-002: UUID Management Strategy

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team
**Related:** [Architecture Document v1.1](../architecture/note-plugin-arch-v1.md)

## Context

The plugin needs to track user identity for:

- Note authorship (who created each note)
- Future cloud sync (V2+): associating notes with user accounts
- Analytics/telemetry (optional, opt-out available)

A critical challenge emerged: **What happens if a user deletes their local database before cloud sync is available?** Without proper UUID persistence, the user would generate a new UUID and be unable to associate future cloud-synced notes with their previous work.

### Requirements

1. Each user must have a stable UUID across database resets
2. UUID must persist even if SQLite database is deleted
3. UUID generation must happen on first plugin launch
4. Must support future cloud sync (V3)
5. Privacy: UUID should be anonymous (no PII)

### Options Considered

#### Option A: UUID Only in Database

- Store UUID in SQLite database
- Pros: Simple, single source of truth
- Cons: ❌ Lost if user deletes database before cloud sync

#### Option B: UUID Only in OS Config File

- Store UUID in platform-specific config directory
- Pros: Persists independently of database
- Cons: Database and config can drift; no single source of truth

#### Option C: Dual Storage (Database + Config File) ✅

- Store UUID in BOTH database AND config file
- Config file acts as backup/authority
- Pros: Survives database deletion; sync mechanism keeps them aligned
- Cons: Slightly more complex implementation

## Decision

We will implement **Option C: Dual Storage Strategy**.

### Implementation Details

```cpp
UUID Storage Locations:
• Primary: SQLite database (user table)
• Backup: OS-specific config file
  - macOS: ~/Library/Application Support/YourPlugin/user.uuid
  - Windows: %APPDATA%\YourPlugin\user.uuid
  - Linux: ~/.config/yourplugin/user.uuid

Initialization Flow:
1. Check if config file exists
   → If yes: Load UUID from config
   → Sync to database if mismatch
2. Else check if database has UUID
   → If yes: Load from database
   → Write to config file as backup
3. Else generate new UUID
   → Write to both config file and database
```

### UUID Format

- Standard UUID v4 (128-bit, random)
- Example: `550e8400-e29b-41d4-a716-446655440000`
- Generated using platform UUID library or Boost.UUID

### Note UUIDs

Each note also gets a UUID, formatted as:

```bash
{user_uuid}-{timestamp}-{random_4_chars}
Example: 550e8400-e29b-41d4-a716-446655440000-1696723200-a3f2
```

This encodes authorship and ensures uniqueness without coordination.

## Consequences

### Positive

- **Survives database deletion**: User UUID persists in config file
- **Cloud sync ready**: Stable identity for future multi-device sync
- **Automatic recovery**: Database rebuild automatically restores UUID from config
- **Privacy-preserving**: UUID is anonymous, contains no PII

### Negative

- **Two sources of truth**: Need sync logic to keep database and config aligned
- **Edge case complexity**: Must handle config file corruption, permission errors, etc.
- **Cross-platform testing**: Different file paths on each OS

### Risks & Mitigation

**Risk**: Config file gets deleted (rare but possible)
**Mitigation**: Database still has UUID; will recreate config file. Only lost if BOTH are deleted.

**Risk**: Config file permissions error (can't write)
**Mitigation**: Fall back to database-only mode; log warning for user

**Risk**: Database and config drift (UUID mismatch)
**Mitigation**: Config file is authoritative; always sync database to match config

## Privacy Considerations

- UUID is **truly anonymous** by default (random, no hardware fingerprint)
- Users can **opt out of tracking** while keeping UUID (needed for cloud sync)
- When opted out:
  - UUID still generated and stored
  - Not sent to analytics/telemetry
  - Only used for note authorship and future cloud sync

## Future Implications (V3: Cloud Sync)

When cloud sync is implemented:

1. User authenticates (email/OAuth)
2. Backend associates user UUID with auth account
3. All notes with that UUID sync to user's account
4. Multi-device sync works because UUID is stable across devices (via config file backup)

## Related Decisions

- [ADR-006: Folders vs Collections Design](ADR-006-folders-collections-design.md) - Also uses UUIDs
- Future ADR: Cloud Sync Architecture (V3)

## References

- [Architecture Document - Section 3: UUID Management](../architecture/note-plugin-arch-v1.md#3-uuid-management-system)
- RFC 4122: UUID Specification
