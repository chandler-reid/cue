# Telemetry Architecture - Requirements Document

**Component:** Centralized Telemetry & Analytics System
**Version:** 1.0
**Last Updated:** 2025-10-07
**Owner:** Infrastructure Team
**Status:** Draft

---

## 1. Overview

### 1.1 Purpose

The Telemetry Architecture provides a centralized, privacy-first system for collecting anonymous usage and performance data across all plugin components. This enables data-driven product decisions, performance optimization, and proactive issue detection while respecting user privacy.

### 1.2 Scope

- **In Scope:**
  - Centralized event registry (single source of truth)
  - Type-safe event builder API
  - Async event queue (non-blocking)
  - Batching and compression
  - Sampling for high-frequency events
  - User opt-in/opt-out
  - Privacy-first design (no PII)
  - Integration with GCP (BigQuery, Cloud Logging)
  - Debug logging and validation
  - Performance monitoring (minimal overhead)
  - Data retention policies
  - GDPR compliance

- **Out of Scope:**
  - Real-time analytics dashboard (view in BigQuery)
  - A/B testing framework (V2)
  - Feature flags (V2)
  - User identification/cohorts (V3)
  - Custom event streaming (BigQuery only in V1)

### 1.3 Design Principles

**1. Privacy First**

- No personally identifiable information (PII)
- User consent required (opt-in/opt-out)
- Anonymous data only
- GDPR compliant

**2. Performance First**

- Zero blocking operations
- < 1ms overhead per event
- Async queue with background processing
- Efficient batching and compression

**3. Developer First**

- Easy to add new events (3 lines of code)
- Centralized configuration (single file)
- Type-safe API (catch errors at compile time)
- Auto-documented (generate docs from definitions)

**4. Operations First**

- Built-in validation (debug mode)
- Comprehensive logging
- Self-monitoring (queue depth, drop rate)
- Graceful degradation (no crashes if telemetry fails)

---

## 2. Functional Requirements

### 2.1 Event Registry

**REQ-TELEMETRY-001: Centralized Event Definitions**

- **Priority:** P0 (Must Have)
- **Description:** All telemetry events defined in single registry
- **Acceptance Criteria:**
  - Single header file: `src/telemetry/event_registry.h`
  - Each event has: name, required fields, optional fields, sampling config
  - Enum for type-safe event references
  - Registration happens at plugin startup (one-time initialization)
  - Events cannot be created without registry entry (compile error)
- **Rationale:** Single source of truth, easy administration
- **Example:**

```cpp
enum class TelemetryEvent {
    NOTE_QUERY_EXECUTED,
    TAG_CREATED,
    ATTACHMENT_OPERATION,
    // All events listed here
};

TelemetryRegistry::registerEvents() {
    define(TelemetryEvent::NOTE_QUERY_EXECUTED, {
        .event_name = "note_query_executed",
        .required_fields = {"query_type", "execution_time_ms"},
        .optional_fields = {"result_count", "used_index"},
        .sample = false,
        .sample_rate = 1.0
    });
}
```

**REQ-TELEMETRY-002: Event Metadata**

- **Priority:** P0 (Must Have)
- **Description:** Each event definition includes metadata
- **Acceptance Criteria:**
  - `event_name`: String identifier (e.g., "note_created")
  - `required_fields`: Fields that must be present
  - `optional_fields`: Fields that may be present
  - `sample`: Whether to sample this event
  - `sample_rate`: Percentage to keep (0.0-1.0)
  - `description`: Human-readable description (for docs)
  - `category`: Event grouping (e.g., "performance", "usage", "errors")
- **Rationale:** Self-documenting, validation support

**REQ-TELEMETRY-003: Dynamic Event Registration**

- **Priority:** P1 (Should Have)
- **Description:** Allow runtime event registration (plugin extensions)
- **Acceptance Criteria:**
  - Core events registered at startup
  - Plugin extensions can register additional events
  - No conflicts between core and extension events
  - Validation prevents duplicate event names
- **Rationale:** Extensibility for future plugins/modules

### 2.2 Event Builder API

**REQ-TELEMETRY-010: Fluent Builder Pattern**

- **Priority:** P0 (Must Have)
- **Description:** Type-safe, fluent API for creating events
- **Acceptance Criteria:**
  - Chainable method calls
  - Type-safe field setters (string, int, double, bool, array)
  - Automatic timestamp injection
  - Automatic session_id injection
  - `send()` method to dispatch event
  - Compile-time validation (enum-based events)
- **Rationale:** Developer ergonomics, type safety
- **Example:**

```cpp
TELEMETRY(NOTE_QUERY_EXECUTED)
    .field("query_type", "get_notes_for_project")
    .field("execution_time_ms", 45)
    .field("result_count", 23)
    .field("used_index", true)
    .send();
```

**REQ-TELEMETRY-011: Field Type Validation**

- **Priority:** P0 (Must Have)
- **Description:** Validate field types match schema
- **Acceptance Criteria:**
  - String fields accept std::string
  - Numeric fields accept int/double
  - Boolean fields accept bool
  - Array fields accept std::vector<std::string>
  - Compile error if wrong type passed
  - Runtime validation in debug mode
- **Rationale:** Prevent data type mismatches in analytics

**REQ-TELEMETRY-012: Required Field Validation**

- **Priority:** P0 (Must Have)
- **Description:** Validate all required fields present before sending
- **Acceptance Criteria:**
  - Debug mode: Assert if required field missing
  - Release mode: Log warning and send anyway (graceful degradation)
  - Test mode: Throw exception (catch in tests)
  - Validation happens in `send()` method
- **Rationale:** Data quality, catch bugs early

### 2.3 Async Queue & Batching

**REQ-TELEMETRY-020: Non-Blocking Event Queue**

- **Priority:** P0 (Must Have)
- **Description:** Events added to queue without blocking caller
- **Acceptance Criteria:**
  - `send()` completes in < 5 microseconds
  - Lock-free queue or minimal lock contention
  - Bounded queue size (max 10,000 events)
  - Drop oldest events when queue full (FIFO)
  - Log warning when dropping events
  - No heap allocation in fast path (pre-allocated)
- **Rationale:** Zero performance impact on plugin
- **Test:**

```cpp
auto start = std::chrono::high_resolution_clock::now();
TELEMETRY(NOTE_CREATED).field(...).send();
auto duration = std::chrono::high_resolution_clock::now() - start;
ASSERT_LT(duration, std::chrono::microseconds(5));
```

**REQ-TELEMETRY-021: Background Worker Thread**

- **Priority:** P0 (Must Have)
- **Description:** Background thread processes queue
- **Acceptance Criteria:**
  - Single worker thread (no thread pool overhead)
  - Drains queue every 30 seconds or when 100 events queued
  - Batches events into single HTTP request
  - Sleeps when queue empty (no busy-wait)
  - Graceful shutdown (flush queue on exit)
  - No crashes if network unavailable
- **Rationale:** Efficient batching, low CPU usage

**REQ-TELEMETRY-022: Event Batching**

- **Priority:** P0 (Must Have)
- **Description:** Multiple events sent in single HTTP request
- **Acceptance Criteria:**
  - Batch size: 100 events or 30 seconds (whichever first)
  - JSON array format: `[{event1}, {event2}, ...]`
  - Gzip compression before sending
  - Retry failed batches (up to 3 times with exponential backoff)
  - Drop batch after 3 failures (log error)
- **Rationale:** Reduce network overhead, improve reliability

**REQ-TELEMETRY-023: Queue Persistence**

- **Priority:** P1 (Should Have)
- **Description:** Persist queue to disk periodically
- **Acceptance Criteria:**
  - Write queue to disk every 5 minutes
  - Use atomic file operations (temp file + rename)
  - Restore queue on plugin startup
  - Delete persisted file after successful send
  - Max file size: 10MB (drop oldest if exceeded)
- **Rationale:** Recover events after crashes

### 2.4 Sampling

**REQ-TELEMETRY-030: Per-Event Sampling**

- **Priority:** P1 (Should Have)
- **Description:** Sample high-frequency events to reduce volume
- **Acceptance Criteria:**
  - Sampling configured in event registry
  - Sample rate: 0.0 (drop all) to 1.0 (keep all)
  - Random sampling (uniform distribution)
  - Include `sample_rate` in event metadata
  - Backend can adjust for sampling (e.g., multiply counts)
- **Rationale:** Control data volume, reduce costs
- **Example:**

```cpp
// Sample 5% of autocomplete events
define(TelemetryEvent::AUTOCOMPLETE_SHOWN, {
    .sample = true,
    .sample_rate = 0.05
});
```

**REQ-TELEMETRY-031: Adaptive Sampling**

- **Priority:** P2 (Nice to Have)
- **Description:** Dynamically adjust sample rate based on queue depth
- **Acceptance Criteria:**
  - If queue > 80% full, reduce sample rate by 50%
  - If queue < 20% full, restore default sample rate
  - Prevents queue overflow during traffic spikes
  - Logged when sample rate changes
- **Rationale:** Self-tuning, prevents data loss

### 2.5 User Consent & Privacy

**REQ-TELEMETRY-040: User Opt-In/Opt-Out**

- **Priority:** P0 (Must Have)
- **Description:** Respect user's tracking preference
- **Acceptance Criteria:**
  - Default: Opt-in (user must enable)
  - Preference stored in `user.tracking_enabled` (database)
  - Setting accessible from Manager window
  - No telemetry sent if disabled
  - Check preference before each batch send (not per event)
  - Setting change takes effect immediately (no restart)
- **Rationale:** User privacy, GDPR compliance

**REQ-TELEMETRY-041: No PII Collection**

- **Priority:** P0 (Must Have)
- **Description:** Never collect personally identifiable information
- **Acceptance Criteria:**
  - Forbidden fields: user names, emails, IP addresses, note content, project names, file paths, hardware IDs
  - Allowed fields: counts, durations, sizes, types, booleans
  - Automated PII detection in CI/CD
  - Manual code review for all new events
  - If PII detected in production, immediate remediation
- **Rationale:** Privacy, GDPR compliance, user trust
- **Test:**

```cpp
TEST(TelemetryPrivacy, NoPIIInEvents) {
    auto event = createNoteCreatedEvent();
    auto json_str = event.dump();

    // Should NOT contain PII
    ASSERT_EQ(json_str.find("note content"), std::string::npos);
    ASSERT_EQ(json_str.find("user@email.com"), std::string::npos);
    ASSERT_EQ(json_str.find("/Users/"), std::string::npos);
}
```

**REQ-TELEMETRY-042: Data Anonymization**

- **Priority:** P0 (Must Have)
- **Description:** Anonymize identifiers that could be traced
- **Acceptance Criteria:**
  - Session IDs: Random, not linked to user UUID
  - New session ID per plugin launch
  - No persistent identifiers across sessions (unless user UUID needed for specific analysis)
  - Hash sensitive values before sending (if unavoidable)
- **Rationale:** Defense in depth for privacy

---

## 3. Non-Functional Requirements

### 3.1 Performance

**REQ-TELEMETRY-NFR-001: Overhead Budget**

- **Priority:** P0 (Must Have)
- **Requirement:** Telemetry adds < 0.1% CPU overhead
- **Measurement:** Profiling with 1000 events/second
- **Acceptance Criteria:**
  - Event creation: < 5 microseconds
  - Queue insertion: < 1 microsecond
  - Background thread: < 0.05% CPU when idle
  - Total overhead: < 0.1% CPU average
- **Rationale:** Must not impact plugin performance

**REQ-TELEMETRY-NFR-002: Memory Budget**

- **Priority:** P0 (Must Have)
- **Requirement:** Telemetry uses < 10MB memory
- **Measurement:** Memory profiler during stress test
- **Acceptance Criteria:**
  - Queue: Max 10MB (10,000 events * 1KB avg)
  - Batch buffer: 1MB (100 events pre-compressed)
  - Persistence buffer: 10MB (disk cache)
  - Total: < 20MB worst case
- **Rationale:** Lightweight, no memory bloat

**REQ-TELEMETRY-NFR-003: Latency Impact**

- **Priority:** P0 (Must Have)
- **Requirement:** Telemetry never blocks main or audio threads
- **Acceptance Criteria:**
  - All network I/O on background thread
  - No synchronous disk writes in fast path
  - Lock-free queue or minimal locking (< 1μs hold time)
  - No heap allocation in event creation (placement new)
- **Rationale:** Audio plugins require real-time performance

### 3.2 Reliability

**REQ-TELEMETRY-NFR-010: Graceful Degradation**

- **Priority:** P0 (Must Have)
- **Requirement:** Telemetry failures never crash plugin
- **Acceptance Criteria:**
  - Network failures: Queue events, retry later
  - Disk full: Drop events, log warning (no crash)
  - Out of memory: Drop events, log error (no crash)
  - Malformed events: Log error, skip (no crash)
  - All telemetry code wrapped in try-catch
- **Rationale:** Telemetry is non-critical, must not break core functionality

**REQ-TELEMETRY-NFR-011: Self-Monitoring**

- **Priority:** P1 (Should Have)
- **Requirement:** Telemetry system monitors itself
- **Acceptance Criteria:**
  - Track events sent, dropped, failed
  - Track queue depth (high water mark)
  - Track batch success/failure rate
  - Send self-monitoring events (meta-telemetry)
  - Alert if drop rate > 10% (log error)
- **Rationale:** Visibility into telemetry health

**REQ-TELEMETRY-NFR-012: Retry Logic**

- **Priority:** P1 (Should Have)
- **Requirement:** Retry failed batch sends
- **Acceptance Criteria:**
  - Retry up to 3 times
  - Exponential backoff: 1s, 2s, 4s
  - Give up after 3 failures (drop batch)
  - Log each retry attempt
  - Don't retry on 4xx errors (client error)
- **Rationale:** Transient network issues shouldn't lose data

### 3.3 Scalability

**REQ-TELEMETRY-NFR-020: High Event Volume**

- **Priority:** P1 (Should Have)
- **Requirement:** Handle 10,000 events/second burst
- **Acceptance Criteria:**
  - Queue doesn't overflow during burst
  - Worker thread drains queue fast enough
  - Sampling kicks in if sustained high volume
  - No performance degradation under load
- **Rationale:** Stress testing, future growth

**REQ-TELEMETRY-NFR-021: Network Efficiency**

- **Priority:** P1 (Should Have)
- **Requirement:** Minimize network bandwidth
- **Acceptance Criteria:**
  - Gzip compression (70-90% reduction)
  - Batching (100 events per request)
  - HTTP/2 or HTTP/3 (connection reuse)
  - Target: < 10KB per batch (compressed)
- **Rationale:** Reduce user bandwidth usage, costs

---

## 4. Security Requirements

### 4.1 Privacy & Data Protection

**REQ-TELEMETRY-SEC-001: PII Prevention**

- **Priority:** P0 (Must Have)
- **Description:** Prevent PII from entering telemetry system
- **Acceptance Criteria:**
  - Automated CI tests scan for PII patterns
  - Regex checks for: emails, phone numbers, file paths, usernames
  - Manual code review required for new events
  - Event builder rejects known PII fields (compile error)
  - Runtime sanitization as last resort (strip suspicious patterns)
- **Rationale:** GDPR, privacy compliance
- **Test:**

```cpp
TEST(TelemetrySecurity, AutoDetectPII) {
    auto event = TelemetryBuilder(NOTE_CREATED);

    // Should reject PII-like fields
    ASSERT_DEATH(event.field("user_email", "test@example.com"), "PII detected");
    ASSERT_DEATH(event.field("file_path", "/Users/john/..."), "PII detected");
}
```

**REQ-TELEMETRY-SEC-002: Transport Security**

- **Priority:** P0 (Must Have)
- **Description:** Secure transmission to backend
- **Acceptance Criteria:**
  - HTTPS only (TLS 1.2+)
  - Certificate validation enabled
  - No plaintext HTTP fallback
  - Timeout if SSL handshake fails
- **Rationale:** Data integrity, man-in-the-middle protection

**REQ-TELEMETRY-SEC-003: Data Retention**

- **Priority:** P1 (Should Have)
- **Description:** Limit telemetry data retention
- **Acceptance Criteria:**
  - Raw events: 90 days
  - Aggregated metrics: 2 years
  - User can request data deletion (GDPR)
  - Backend auto-deletes expired data
- **Rationale:** GDPR right to erasure, storage costs

**REQ-TELEMETRY-SEC-004: Opt-Out Enforcement**

- **Priority:** P0 (Must Have)
- **Description:** Honor user opt-out preference
- **Acceptance Criteria:**
  - Check `tracking_enabled` before sending batch
  - If disabled, drop entire queue (no send)
  - Don't even queue events if disabled (fast path check)
  - Preference changes take effect immediately
- **Rationale:** User privacy, legal compliance

### 4.2 Access Control

**REQ-TELEMETRY-SEC-010: Backend Authentication**

- **Priority:** P0 (Must Have)
- **Description:** Authenticate with backend telemetry service
- **Acceptance Criteria:**
  - API key required for all requests
  - API key embedded in plugin (obfuscated)
  - Rotate API key quarterly
  - Rate limiting on backend (prevent abuse)
  - Reject requests with invalid/expired keys
- **Rationale:** Prevent unauthorized data injection

**REQ-TELEMETRY-SEC-011: Key Obfuscation**

- **Priority:** P1 (Should Have)
- **Description:** Obfuscate API key in binary
- **Acceptance Criteria:**
  - Don't store key as plaintext string
  - Use XOR encoding or similar
  - Key split across multiple locations
  - Makes reverse engineering harder (not impossible)
- **Rationale:** Defense in depth, deter casual tampering

---

## 5. Testing Requirements

### 5.1 Unit Tests

**REQ-TEST-TELEMETRY-001: Event Registry Tests**

- Test event registration
- Test duplicate event name rejection
- Test required field validation
- Test optional field handling
- Test sampling configuration

**REQ-TEST-TELEMETRY-002: Event Builder Tests**

- Test fluent API chaining
- Test field type validation
- Test required field enforcement (debug mode)
- Test invalid field names (debug mode)
- Test multiple events can be created

**REQ-TEST-TELEMETRY-003: Queue Tests**

- Test queue insertion (fast path)
- Test queue overflow (drop oldest)
- Test queue draining (worker thread)
- Test bounded queue size
- Test concurrent access (thread safety)

**REQ-TEST-TELEMETRY-004: Batching Tests**

- Test batch size limits (100 events)
- Test batch timeout (30 seconds)
- Test compression (gzip)
- Test JSON array format
- Test empty batch handling

**REQ-TEST-TELEMETRY-005: Sampling Tests**

- Test sample rate enforcement
- Test uniform distribution (chi-squared test)
- Test 0% sample rate (drop all)
- Test 100% sample rate (keep all)
- Test 50% sample rate (approx half)

**REQ-TEST-TELEMETRY-006: Privacy Tests**

- Test PII detection (automated)
- Test opt-out enforcement
- Test no events sent when disabled
- Test session ID generation (randomness)
- Test anonymization functions

### 5.2 Integration Tests

**REQ-TEST-TELEMETRY-010: End-to-End Flow**

- Create event → Queue → Batch → Send → Verify received
- Test with mock HTTP server
- Verify JSON format matches schema
- Verify compression works
- Verify retry logic on failure

**REQ-TEST-TELEMETRY-011: Cross-Component Tests**

- Note Engine creates event → Telemetry sends
- Tag system creates event → Telemetry sends
- Multiple components creating events concurrently
- Verify all events queued correctly

**REQ-TEST-TELEMETRY-012: Performance Tests**

- Measure event creation overhead (< 5μs)
- Measure queue insertion overhead (< 1μs)
- Stress test: 10,000 events/second
- Memory leak test (run for 1 hour)
- CPU usage test (< 0.1% average)

**REQ-TEST-TELEMETRY-013: Reliability Tests**

- Network failure during send → Retry → Success
- Disk full during persistence → Graceful degradation
- Out of memory → Drop events, no crash
- Malformed event → Log error, skip
- Plugin crash → Restore queue from disk

### 5.3 Validation Tests

**REQ-TEST-TELEMETRY-020: Schema Validation**

- Validate all events match registry schema
- Validate required fields present
- Validate field types correct
- Validate no unknown fields (typos)
- Run validation in CI pipeline

**REQ-TEST-TELEMETRY-021: PII Detection Tests**

- Test regex patterns for PII
- Test with known PII examples (emails, paths)
- Test with edge cases (IP addresses, phone numbers)
- False positives acceptable (better safe than sorry)
- Run in CI pipeline

---

## 6. Logging Considerations

### 6.1 Debug Logging

**REQ-TELEMETRY-LOG-001: Debug Mode Logging**

- **Priority:** P1 (Should Have)
- **Description:** Verbose logging in debug builds
- **Acceptance Criteria:**
  - Log each event created (event name, fields)
  - Log queue operations (enqueue, dequeue, drop)
  - Log batch operations (size, compression ratio)
  - Log network operations (send, retry, failure)
  - Log validation failures (missing fields, wrong types)
  - Use log levels: TRACE, DEBUG, INFO, WARN, ERROR
  - Disable in release builds (performance)
- **Rationale:** Debugging, development visibility

**REQ-TELEMETRY-LOG-002: Validation Error Logging**

- **Priority:** P0 (Must Have)
- **Description:** Log validation errors in debug mode
- **Acceptance Criteria:**
  - Missing required field → ERROR log + assert
  - Wrong field type → ERROR log + assert
  - Unknown field name → WARN log (typo?)
  - PII detected → ERROR log + assert
  - Include event name and problematic field
- **Rationale:** Catch bugs during development

### 6.2 Production Logging

**REQ-TELEMETRY-LOG-010: Error Logging**

- **Priority:** P0 (Must Have)
- **Description:** Log critical errors in production
- **Acceptance Criteria:**
  - Network failures → WARN (expected, retryable)
  - Persistent network failure (3 retries) → ERROR
  - Queue overflow → WARN (include drop count)
  - Disk full → ERROR
  - Unexpected exceptions → ERROR (include stack trace)
  - Don't log every event (too verbose)
- **Rationale:** Monitoring, troubleshooting

**REQ-TELEMETRY-LOG-011: Rate Limiting**

- **Priority:** P1 (Should Have)
- **Description:** Rate limit log messages
- **Acceptance Criteria:**
  - Don't log same error repeatedly
  - Max 1 log per message per second
  - "Suppressed N identical messages" note
  - Prevents log spam
- **Rationale:** Log readability, performance

### 6.3 Monitoring & Alerting

**REQ-TELEMETRY-LOG-020: Self-Monitoring Metrics**

- **Priority:** P1 (Should Have)
- **Description:** Log telemetry health metrics
- **Acceptance Criteria:**
  - Log queue depth every 60 seconds (if > 50%)
  - Log drop rate if > 5%
  - Log batch success rate if < 90%
  - Log average event creation time
  - Send metrics as telemetry events (meta-telemetry)
- **Rationale:** Proactive issue detection

**REQ-TELEMETRY-LOG-021: Alerting Thresholds**

- **Priority:** P2 (Nice to Have)
- **Description:** Define alert thresholds for ops
- **Acceptance Criteria:**
  - Drop rate > 10% → Alert (data loss)
  - Queue depth > 80% sustained → Alert (overflow risk)
  - Batch failure rate > 20% → Alert (backend issue)
  - CPU usage > 0.5% → Alert (performance regression)
- **Rationale:** Operational visibility

---

## 7. Implementation Architecture

### 7.1 Component Overview

```
┌──────────────────────────────────────────────────────────────┐
│                     Plugin Components                         │
│  (Note Engine, Tag System, Parser, UI, etc.)                 │
└───────────────────────┬──────────────────────────────────────┘
                        │ TELEMETRY(EVENT).field(...).send()
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                   Event Registry                              │
│  - Event definitions (enum + metadata)                        │
│  - Validation schemas                                         │
│  - Sampling configuration                                     │
└───────────────────────┬──────────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                   Event Builder                               │
│  - Fluent API                                                 │
│  - Type safety                                                │
│  - Field validation                                           │
└───────────────────────┬──────────────────────────────────────┘
                        │
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                   Telemetry Client                            │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Async Queue (lock-free, bounded, FIFO)               │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Worker Thread                                         │  │
│  │  - Drain queue every 30s or 100 events                │  │
│  │  - Batch events                                        │  │
│  │  - Gzip compress                                       │  │
│  │  - HTTP POST to backend                               │  │
│  │  - Retry on failure                                   │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Persistence (optional)                                │  │
│  │  - Write queue to disk every 5 min                    │  │
│  │  - Restore on startup                                 │  │
│  └────────────────────────────────────────────────────────┘  │
└───────────────────────┬──────────────────────────────────────┘
                        │ HTTPS POST
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                   GCP Backend                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐ │
│  │  Cloud Run     │  │  BigQuery      │  │  Cloud Logging │ │
│  │  (Ingestion)   │──│  (Analytics)   │  │  (Errors)      │ │
│  └────────────────┘  └────────────────┘  └────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

### 7.2 Code Structure

```
src/telemetry/
├── event_registry.h          # Event definitions (SINGLE FILE)
├── event_registry.cpp        # Registration logic
├── telemetry_builder.h       # Fluent API
├── telemetry_builder.cpp
├── telemetry_client.h        # Queue, batching, sending
├── telemetry_client.cpp
├── telemetry_macros.h        # TELEMETRY() macro
├── privacy_guard.h           # PII detection
├── privacy_guard.cpp
└── tests/
    ├── event_registry_test.cpp
    ├── builder_test.cpp
    ├── client_test.cpp
    ├── privacy_test.cpp
    └── integration_test.cpp
```

### 7.3 Event Registry (Centralized)

```cpp
// src/telemetry/event_registry.h
#pragma once

#include <string>
#include <vector>
#include <unordered_map>

enum class TelemetryEvent {
    // Note Engine
    NOTE_CREATED,
    NOTE_QUERY_EXECUTED,
    NOTE_DELETED,
    SLOW_QUERY_DETECTED,

    // Attachments
    ATTACHMENT_ADDED,
    ATTACHMENT_DELETED,
    STORAGE_QUOTA_EXCEEDED,

    // Tags
    TAG_CREATED,
    TAG_APPLIED,
    TAG_FILTER_APPLIED,

    // Parser
    DAW_PROJECT_PARSED,
    TRACK_RESOLUTION_COMPLETED,

    // UI
    WINDOW_OPENED,
    SEARCH_PERFORMED,

    // Add more events here...
};

enum class EventCategory {
    PERFORMANCE,
    USAGE,
    ERRORS,
    SECURITY
};

struct EventDefinition {
    std::string event_name;
    EventCategory category;
    std::string description;
    std::vector<std::string> required_fields;
    std::vector<std::string> optional_fields;
    bool sample;
    double sample_rate;
};

class TelemetryRegistry {
public:
    static TelemetryRegistry& instance();

    void registerEvents();
    const EventDefinition& getDefinition(TelemetryEvent event) const;

    // For documentation generation
    std::unordered_map<TelemetryEvent, EventDefinition> getAllDefinitions() const;

private:
    void define(TelemetryEvent event, EventDefinition def);
    std::unordered_map<TelemetryEvent, EventDefinition> definitions_;
};
```

```cpp
// src/telemetry/event_registry.cpp
#include "event_registry.h"

TelemetryRegistry& TelemetryRegistry::instance() {
    static TelemetryRegistry registry;
    return registry;
}

void TelemetryRegistry::registerEvents() {
    // Note Engine Events
    define(TelemetryEvent::NOTE_CREATED, {
        .event_name = "note_created",
        .category = EventCategory::USAGE,
        .description = "User created a new note",
        .required_fields = {"has_time_range", "has_track", "has_attachments"},
        .optional_fields = {"tag_count", "content_length"},
        .sample = false,
        .sample_rate = 1.0
    });

    define(TelemetryEvent::NOTE_QUERY_EXECUTED, {
        .event_name = "note_query_executed",
        .category = EventCategory::PERFORMANCE,
        .description = "Database query for notes executed",
        .required_fields = {"query_type", "execution_time_ms", "result_count"},
        .optional_fields = {"used_index", "filters_used", "database_size_mb"},
        .sample = false,
        .sample_rate = 1.0
    });

    define(TelemetryEvent::SLOW_QUERY_DETECTED, {
        .event_name = "slow_query_detected",
        .category = EventCategory::PERFORMANCE,
        .description = "Query took longer than threshold",
        .required_fields = {"query_type", "execution_time_ms"},
        .optional_fields = {"result_count", "used_index"},
        .sample = false,
        .sample_rate = 1.0
    });

    // High-frequency events (sample)
    define(TelemetryEvent::SEARCH_PERFORMED, {
        .event_name = "search_performed",
        .category = EventCategory::USAGE,
        .description = "User performed a search",
        .required_fields = {"query_length", "result_count"},
        .optional_fields = {"execution_time_ms"},
        .sample = true,
        .sample_rate = 0.05  // 5% sampling
    });

    // Add all other events here...
}
```

### 7.4 Event Builder (Type-Safe API)

```cpp
// src/telemetry/telemetry_builder.h
#pragma once

#include "event_registry.h"
#include "telemetry_client.h"
#include <nlohmann/json.hpp>

class TelemetryBuilder {
public:
    TelemetryBuilder(TelemetryClient& client, TelemetryEvent event);

    // Type-safe field setters (fluent API)
    TelemetryBuilder& field(const std::string& name, const std::string& value);
    TelemetryBuilder& field(const std::string& name, int value);
    TelemetryBuilder& field(const std::string& name, double value);
    TelemetryBuilder& field(const std::string& name, bool value);
    TelemetryBuilder& field(const std::string& name, const std::vector<std::string>& value);

    // Send the event
    void send();

private:
    void validateFields();
    bool shouldSample();

    TelemetryClient& client_;
    TelemetryEvent event_;
    const EventDefinition& definition_;
    nlohmann::json json_;
};
```

```cpp
// src/telemetry/telemetry_builder.cpp
#include "telemetry_builder.h"
#include "privacy_guard.h"
#include <random>

TelemetryBuilder::TelemetryBuilder(TelemetryClient& client, TelemetryEvent event)
    : client_(client)
    , event_(event)
    , definition_(TelemetryRegistry::instance().getDefinition(event))
{
    json_["event"] = definition_.event_name;
    json_["timestamp"] = std::time(nullptr);
    json_["category"] = static_cast<int>(definition_.category);
    json_["properties"] = nlohmann::json::object();
}

TelemetryBuilder& TelemetryBuilder::field(const std::string& name, const std::string& value) {
    #ifdef DEBUG
    // Debug mode: Check for PII
    if (PrivacyGuard::containsPII(name, value)) {
        FATAL_ERROR("PII detected in telemetry field: {}", name);
    }
    #endif

    json_["properties"][name] = value;
    return *this;
}

// Similar for other types...

void TelemetryBuilder::send() {
    // Validate in debug mode
    #ifdef DEBUG
    validateFields();
    #endif

    // Apply sampling
    if (definition_.sample && !shouldSample()) {
        return;  // Drop event
    }

    // Send to client (adds to queue)
    client_.sendEvent(json_);
}

void TelemetryBuilder::validateFields() {
    // Check required fields present
    for (const auto& field : definition_.required_fields) {
        if (!json_["properties"].contains(field)) {
            FATAL_ERROR("Missing required field '{}' for event '{}'",
                       field, definition_.event_name);
        }
    }

    // Check for unknown fields (typos)
    for (auto& [field, value] : json_["properties"].items()) {
        bool is_valid =
            std::find(definition_.required_fields.begin(),
                     definition_.required_fields.end(), field) != definition_.required_fields.end() ||
            std::find(definition_.optional_fields.begin(),
                     definition_.optional_fields.end(), field) != definition_.optional_fields.end();

        if (!is_valid) {
            logWarning("Unknown field '{}' for event '{}' (typo?)",
                      field, definition_.event_name);
        }
    }
}

bool TelemetryBuilder::shouldSample() {
    static std::random_device rd;
    static std::mt19937 gen(rd());
    static std::uniform_real_distribution<> dis(0.0, 1.0);

    return dis(gen) <= definition_.sample_rate;
}
```

### 7.5 Telemetry Client (Queue & Sending)

```cpp
// src/telemetry/telemetry_client.h
#pragma once

#include <queue>
#include <thread>
#include <mutex>
#include <atomic>
#include <nlohmann/json.hpp>

class TelemetryClient {
public:
    static TelemetryClient& instance();

    void initialize();
    void shutdown();

    // Non-blocking: Adds to queue
    void sendEvent(const nlohmann::json& event);

    // Configuration
    void setEnabled(bool enabled);
    bool isEnabled() const;

    // Statistics
    struct Stats {
        size_t events_queued;
        size_t events_sent;
        size_t events_dropped;
        size_t batches_sent;
        size_t batches_failed;
    };
    Stats getStats() const;

private:
    TelemetryClient() = default;

    void workerLoop();
    void processBatch();
    bool sendBatchToBackend(const nlohmann::json& batch);
    void persistQueue();
    void restoreQueue();

    static constexpr size_t MAX_QUEUE_SIZE = 10000;
    static constexpr size_t BATCH_SIZE = 100;
    static constexpr int BATCH_INTERVAL_SECONDS = 30;

    std::queue<nlohmann::json> event_queue_;
    std::mutex queue_mutex_;
    std::thread worker_thread_;
    std::atomic<bool> running_{false};
    std::atomic<bool> enabled_{false};

    Stats stats_;
    std::mutex stats_mutex_;
};
```

### 7.6 Convenience Macros

```cpp
// src/telemetry/telemetry_macros.h
#pragma once

#include "telemetry_builder.h"
#include "telemetry_client.h"

// Main macro for creating events
#define TELEMETRY(event) \
    TelemetryBuilder(TelemetryClient::instance(), TelemetryEvent::event)

// Automatic profiling wrapper
#define TELEMETRY_PROFILE_SCOPE(event_name, code_block) \
    do { \
        auto __start = std::chrono::high_resolution_clock::now(); \
        code_block; \
        auto __duration = std::chrono::duration_cast<std::chrono::milliseconds>( \
            std::chrono::high_resolution_clock::now() - __start \
        ); \
        TELEMETRY(event_name) \
            .field("execution_time_ms", __duration.count()) \
            .send(); \
    } while(0)
```

### 7.7 Usage Examples

```cpp
// Simple event
TELEMETRY(NOTE_CREATED)
    .field("has_time_range", true)
    .field("has_track", true)
    .field("has_attachments", false)
    .field("tag_count", 3)
    .send();

// Performance event
auto start = std::chrono::high_resolution_clock::now();
auto notes = database_.query(...);
auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(
    std::chrono::high_resolution_clock::now() - start
);

TELEMETRY(NOTE_QUERY_EXECUTED)
    .field("query_type", "get_notes_for_project")
    .field("execution_time_ms", duration.count())
    .field("result_count", static_cast<int>(notes.size()))
    .field("used_index", true)
    .send();

// Slow query detection (automatic)
if (duration.count() > 200) {
    TELEMETRY(SLOW_QUERY_DETECTED)
        .field("query_type", "search_notes")
        .field("execution_time_ms", duration.count())
        .field("result_count", static_cast<int>(notes.size()))
        .send();
}
```

---

## 8. Privacy Guard (PII Detection)

```cpp
// src/telemetry/privacy_guard.h
#pragma once

#include <string>
#include <regex>

class PrivacyGuard {
public:
    // Check if field name or value contains PII
    static bool containsPII(const std::string& field_name, const std::string& value);

    // Individual checks
    static bool looksLikeEmail(const std::string& str);
    static bool looksLikeFilePath(const std::string& str);
    static bool looksLikeIPAddress(const std::string& str);
    static bool looksLikePhoneNumber(const std::string& str);
    static bool isBlacklistedField(const std::string& field_name);

private:
    static const std::regex email_regex;
    static const std::regex filepath_regex;
    static const std::regex ip_regex;
    static const std::regex phone_regex;
    static const std::vector<std::string> blacklisted_fields;
};
```

```cpp
// src/telemetry/privacy_guard.cpp
#include "privacy_guard.h"

const std::regex PrivacyGuard::email_regex(
    R"([a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})"
);

const std::regex PrivacyGuard::filepath_regex(
    R"((/[^/\s]+)+|([A-Z]:\\[^\s]+))"
);

const std::regex PrivacyGuard::ip_regex(
    R"(\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b)"
);

const std::vector<std::string> PrivacyGuard::blacklisted_fields = {
    "user_email", "email", "username", "user_name",
    "file_path", "filepath", "path",
    "note_content", "content", "text",
    "project_name", "projectname"
};

bool PrivacyGuard::containsPII(const std::string& field_name, const std::string& value) {
    return isBlacklistedField(field_name) ||
           looksLikeEmail(value) ||
           looksLikeFilePath(value) ||
           looksLikeIPAddress(value) ||
           looksLikePhoneNumber(value);
}

bool PrivacyGuard::isBlacklistedField(const std::string& field_name) {
    std::string lower_name = toLowerCase(field_name);
    return std::find(blacklisted_fields.begin(), blacklisted_fields.end(), lower_name)
           != blacklisted_fields.end();
}

// Implement regex checks...
```

---

## 9. Acceptance Criteria

### 9.1 V1 Success Criteria

**Must Have (P0):**

- ✅ Centralized event registry (single file)
- ✅ Type-safe event builder API
- ✅ Non-blocking async queue (< 5μs overhead)
- ✅ Background worker thread (batching, sending)
- ✅ User opt-in/opt-out
- ✅ No PII collection (automated detection)
- ✅ HTTPS transport security
- ✅ Graceful degradation (no crashes on failure)
- ✅ Performance: < 0.1% CPU, < 10MB memory
- ✅ Unit tests (80% coverage)
- ✅ Integration tests (end-to-end)

**Should Have (P1):**

- ✅ Event sampling (per-event configuration)
- ✅ Queue persistence (crash recovery)
- ✅ Retry logic (exponential backoff)
- ✅ Self-monitoring (meta-telemetry)
- ✅ Debug logging
- ✅ Error logging (production)
- ✅ PII detection (regex + blacklist)

**Nice to Have (P2):**

- ✅ Adaptive sampling (queue-based)
- ✅ Auto-generated documentation
- ✅ Alerting thresholds

---

## 10. Open Questions

1. **Should we use HTTP/2 or HTTP/1.1 for backend communication?**
   - HTTP/2: Better performance (multiplexing)
   - HTTP/1.1: Broader compatibility
   - **Recommendation:** HTTP/2 with HTTP/1.1 fallback

2. **Should we compress events individually or batch-level?**
   - Individual: Better for large events, more overhead
   - Batch: More efficient, industry standard
   - **Decision:** Batch-level gzip compression

3. **What backend should we use?**
   - Cloud Run (serverless ingestion) → BigQuery (analytics)
   - Already designed for update system telemetry
   - **Decision:** Reuse existing GCP infrastructure

4. **Should we support custom event fields (user-defined)?**
   - Pro: Flexibility for future use cases
   - Con: Harder to validate, analyze
   - **Decision:** No in V1, registry-only approach

---

## 11. Document Revision History

| Version | Date       | Author | Changes                              |
|---------|------------|--------|--------------------------------------|
| 1.0     | 2025-10-07 | Team   | Initial telemetry architecture       |

---

**Next Steps:**

1. Review and approve requirements
2. Implement event registry (centralized definitions)
3. Implement event builder (fluent API)
4. Implement telemetry client (queue, batching, sending)
5. Implement privacy guard (PII detection)
6. Write comprehensive tests (unit, integration, validation)
7. Integrate with existing components (Note Engine, Tags, Parser)
8. Deploy backend ingestion service (Cloud Run + BigQuery)
