# ADR-007: Database Technology Selection

**Status:** Accepted
**Date:** 2025-10-07
**Deciders:** Product Team

## Context

The plugin needs local storage for:

- User notes (content, metadata, timestamps)
- DAW project structure (tracks, plugins)
- Folders, collections, tags
- User preferences

Storage must be fast, reliable, offline-first, cross-platform, and embeddable.

## Decision

Use **SQLite** as the embedded database.

### Rationale

SQLite is the gold standard for embedded databases:

- Proven, zero configuration, single file
- ACID compliant, fast, small footprint
- Cross-platform, public domain

### Alternatives Considered

- JSON files: Too slow for queries
- Custom binary: Reinventing the wheel
- Key-value store: Less flexible
- PostgreSQL/MySQL: Overkill, requires server

## Consequences

**Positive:** Industry-standard, rich querying, transactions, indexing
**Negative:** Single-writer limitation (acceptable), manual migrations

## References

- [Architecture Document - Section 2](../architecture/note-plugin-arch-v1.md#2-data-model-sqlite-schema)
