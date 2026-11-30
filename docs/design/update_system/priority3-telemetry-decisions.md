# Priority 3: Telemetry & Analytics - Decision Document

## Core Principles

### 1. Privacy-First Design

- **Default**: MINIMAL telemetry (no persistent IDs, aggregate only)
- **No PII**: No IP addresses, emails, or identifiable information
- **User control**: Opt-in/opt-out, always accessible in settings
- **GDPR compliant**: Data export, deletion on request, regional storage
- **Transparent**: Clear explanation of what's collected and why

### 2. Telemetry Levels

**MINIMAL** (default):

- Anonymous aggregate metrics only
- No persistent user/session IDs
- Update success/failure counts
- No detailed diagnostics

**STANDARD** (opt-in):

- Rotating session IDs (new per session)
- Crash reports with sanitized stack traces
- Update event lifecycle
- DAW compatibility metrics

**DETAILED** (opt-in):

- Enhanced crash dumps
- Performance metrics
- Feature usage (anonymized)

## Event Taxonomy

### Critical Update Events (Always Tracked)

```text
Update Lifecycle:
- update_check_started
- update_check_completed
- update_check_failed
- update_available
- update_download_started
- update_download_progress (25%, 50%, 75%, 100%)
- update_download_completed
- update_download_failed
- update_verification_started
- update_verification_completed
- update_verification_failed
- update_install_started
- update_install_completed
- update_install_failed
- update_rollback_triggered
- update_rollback_completed
```

### Rollout Decision Metrics (Essential)

```text
Plugin Health:
- plugin_crash (with version, platform, DAW)
- plugin_load_failed
- plugin_load_succeeded
- plugin_session_duration
- plugin_unload_clean
- plugin_unload_crash
```

### Optional Events (Opt-in Only)

```text
- feature_used (anonymized)
- ui_interaction_type (anonymized)
- performance_metrics (render time, memory usage)
```

## Data Infrastructure

### Cloud Logging (Real-time Monitoring)

**Purpose**: Immediate detection of rollout issues

**Configuration**:

- Structured logs with severity levels
- 7-day retention
- Streaming export to BigQuery
- Log-based metrics for alerting

**Usage**:

```cpp
cloudLogging.logEvent({
    "severity": "ERROR",
    "labels": {
        "event_type": "plugin_crash",
        "plugin_version": "1.2.0",
        "platform": "macos"
    },
    "jsonPayload": {
        "crash_type": "SEGFAULT",
        "stack_trace": "...",
        "daw_host": "Logic Pro"
    }
});
```

### BigQuery (Long-term Analytics)

**Purpose**: Historical analysis, rollout decisions

**Schema Design**:

**crashes table**:

```sql
CREATE TABLE plugin_telemetry.crashes (
  crash_id STRING NOT NULL,
  timestamp TIMESTAMP NOT NULL,
  plugin_version STRING NOT NULL,
  crash_type STRING NOT NULL,
  signal STRING,
  stack_trace STRING,
  stack_trace_hash STRING,
  platform STRING NOT NULL,
  daw_host STRING,
  session_id STRING,
  metadata JSON
)
PARTITION BY DATE(timestamp)
CLUSTER BY plugin_version, platform, crash_type
OPTIONS(partition_expiration_days=90);
```

**update_events table**:

```sql
CREATE TABLE plugin_telemetry.update_events (
  event_id STRING NOT NULL,
  timestamp TIMESTAMP NOT NULL,
  event_type STRING NOT NULL,
  plugin_version STRING NOT NULL,
  platform STRING NOT NULL,
  update_channel STRING NOT NULL,
  success BOOL NOT NULL,
  session_id STRING,
  error_code STRING,
  duration_ms INT64
)
PARTITION BY DATE(timestamp)
CLUSTER BY plugin_version, platform, event_type;
```

**rollout_status table**:

```sql
CREATE TABLE plugin_telemetry.rollout_status (
  version STRING NOT NULL,
  platform STRING NOT NULL,
  channel STRING NOT NULL,
  current_percentage INT64 NOT NULL,
  status STRING NOT NULL,
  success_rate FLOAT64,
  crash_rate FLOAT64,
  total_installs INT64,
  last_updated_at TIMESTAMP
)
CLUSTER BY version, platform, status;
```

**rollout_actions table** (audit trail):

```sql
CREATE TABLE plugin_telemetry.rollout_actions (
  timestamp TIMESTAMP NOT NULL,
  version STRING NOT NULL,
  platform STRING NOT NULL,
  channel STRING NOT NULL,
  action STRING NOT NULL,
  reason STRING,
  new_percentage INT64
)
PARTITION BY DATE(timestamp);
```

## Crash Reporting

### Cross-Platform Implementation

**macOS/Linux** (POSIX signals):

```cpp
void setupCrashHandlers() {
    struct sigaction sa;
    sa.sa_sigaction = &signalHandler;
    sa.sa_flags = SA_SIGINFO | SA_ONSTACK;
    sigemptyset(&sa.sa_mask);

    sigaction(SIGSEGV, &sa, nullptr);
    sigaction(SIGABRT, &sa, nullptr);
    sigaction(SIGBUS, &sa, nullptr);

    // Alternate stack for stack overflow crashes
    stack_t ss;
    ss.ss_sp = malloc(SIGSTKSZ);
    ss.ss_size = SIGSTKSZ;
    ss.ss_flags = 0;
    sigaltstack(&ss, nullptr);
}
```

**Windows** (Structured Exception Handling):

```cpp
void setupCrashHandlers() {
    SetUnhandledExceptionFilter(&windowsExceptionHandler);
    _set_purecall_handler(&purCallHandler);
}
```

### Stack Trace Sanitization

**Privacy Requirements**:

- Remove absolute paths (keep only filenames)
- Strip user directories (`/Users/<user>` → `/Users/<user>`)
- Remove plugin-specific paths with user data
- Keep only relevant frames for debugging

**Example**:

```text
Before: /Users/john/Library/Audio/Plug-Ins/VST3/MyPlugin.vst3/Contents/MacOS/MyPlugin
After:  <plugin>/Contents/MacOS/MyPlugin
```

### Crash Upload Flow

1. Crash occurs → handler invoked
2. Capture stack trace (with demangling)
3. **Always** write to local disk
4. Sanitize stack trace
5. Upload to Cloud Logging (only if user consented)
6. Queue for BigQuery batch insert

## Rollout Automation Integration

### Health Check Function

```sql
CREATE OR REPLACE FUNCTION plugin_telemetry.check_rollout_health(
  target_version STRING,
  target_platform STRING,
  lookback_hours INT64
)
RETURNS STRUCT<
  is_healthy BOOL,
  success_rate FLOAT64,
  crash_rate FLOAT64,
  total_installs INT64,
  recommendation STRING
>
AS (
  WITH metrics AS (
    SELECT
      COUNT(*) as total_attempts,
      SUM(CASE WHEN success THEN 1 ELSE 0 END) as successful_installs
    FROM plugin_telemetry.update_events
    WHERE
      plugin_version = target_version
      AND platform = target_platform
      AND event_type IN ('update_install_completed', 'update_install_failed')
      AND timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL lookback_hours HOUR)
  ),
  crashes AS (
    SELECT COUNT(*) as crash_count
    FROM plugin_telemetry.crashes
    WHERE
      plugin_version = target_version
      AND platform = target_platform
      AND timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL lookback_hours HOUR)
  )
  SELECT AS STRUCT
    CASE
      WHEN m.total_attempts < 10 THEN FALSE
      WHEN SAFE_DIVIDE(m.successful_installs, m.total_attempts) < 0.98 THEN FALSE
      WHEN SAFE_DIVIDE(c.crash_count, m.total_attempts) > 0.01 THEN FALSE
      ELSE TRUE
    END as is_healthy,

    SAFE_DIVIDE(m.successful_installs, m.total_attempts) as success_rate,
    SAFE_DIVIDE(c.crash_count, m.total_attempts) as crash_rate,
    m.total_attempts as total_installs,

    CASE
      WHEN m.total_attempts < 10 THEN 'INSUFFICIENT_DATA'
      WHEN SAFE_DIVIDE(c.crash_count, m.total_attempts) > 0.05 THEN 'HALT_AND_ROLLBACK'
      WHEN SAFE_DIVIDE(m.successful_installs, m.total_attempts) < 0.95 THEN 'PAUSE'
      WHEN SAFE_DIVIDE(m.successful_installs, m.total_attempts) >= 0.99
           AND m.total_attempts >= 100 THEN 'INCREASE_PERCENTAGE'
      ELSE 'CONTINUE'
    END as recommendation
  FROM metrics m, crashes c
);
```

### Rollout Controller Logic

**Service**: Cloud Run (single instance)
**Trigger**: Cloud Scheduler (hourly)
**Flow**:

1. Load current manifest
2. For each platform/channel with active rollout:

   ```cpp
   auto metrics = bqClient->getRolloutHealthMetrics(version, platform, 1);
   auto decision = evaluateRollout(metrics, currentPercentage);
   executeDecision(decision);
   ```

3. Publish updated manifest

**Decision Tree**:

```cpp
if (crashRate > 0.05) {
    return HALT_AND_ROLLBACK;  // Critical
}
if (successRate < 0.95 && totalInstalls >= 10) {
    return PAUSE;  // Investigate
}
if (crashRate > 0.01 && totalInstalls >= 10) {
    return PAUSE;  // Monitor
}
if (totalInstalls < minimumSamples) {
    return CONTINUE;  // Wait for data
}
if (successRate >= 0.99 && totalInstalls >= 50) {
    return INCREASE_PERCENTAGE;  // Progress
}
return CONTINUE;  // Monitor
```

### Thresholds

- **Minimum success rate**: 98%
- **Maximum crash rate**: 1%
- **Minimum samples per tier**: 10
- **Minimum samples for progression**: 50
- **Critical crash rate (rollback)**: 5%

## Monitoring & Alerts

### Critical Alerts (Cloud Monitoring)

**High Crash Rate**:

- Trigger: Crash rate > 2% in past hour
- Action: Email + Slack notification
- Severity: WARNING

**Update Failure Spike**:

- Trigger: Install failure rate > 5%
- Action: Email notification
- Severity: WARNING

**Automatic Rollback**:

- Trigger: Rollout status = 'HALTED'
- Action: PagerDuty + Email + Slack
- Severity: CRITICAL

### Dashboard (Looker Studio)

**Overview Page**:

- Active users (24h)
- Current crash rate
- Version adoption percentage
- Time series: Crashes over time

**Rollout Monitor**:

- Table: Active rollouts (version, platform, %, status)
- Time series: Install success rate
- Time series: Crash rate
- Geo map: Regional rollout

**Crash Analysis**:

- Table: Top crashes (stack trace hash, count)
- Bar chart: Crashes by DAW
- Bar chart: Crashes by platform
- Detail drill-down to full stack trace

**DAW Compatibility**:

- Heat map: Success rate by DAW × Version
- Table: Compatibility matrix
- Bar chart: Most problematic DAWs

## User Consent Management

### First-Run Dialog

```html
<h2>Help Improve Updates</h2>
<p>Collect anonymous usage data to:</p>
<ul>
  <li>Detect update failures early</li>
  <li>Ensure DAW compatibility</li>
  <li>Improve stability</li>
</ul>

<label>
  <input type="radio" name="level" value="minimal" checked>
  <strong>Minimal</strong> - Only anonymous update success/failure
</label>
<label>
  <input type="radio" name="level" value="standard">
  <strong>Standard</strong> - Update metrics + crash reports
</label>
<label>
  <input type="radio" name="level" value="none">
  <strong>None</strong> - Don't send any data
</label>

<p>No personal information collected. <a href="#">View details</a></p>
```

### Settings Panel

```json
{
  "telemetry": {
    "enabled": true,
    "level": "standard",
    "lastConsentDate": "2025-10-06T12:00:00Z",
    "collectionTypes": {
      "updateEvents": true,
      "crashReports": true,
      "performanceMetrics": false,
      "featureUsage": false
    },
    "dataRetention": "90_days",
    "exportUrl": "https://yourplugin.com/data-export"
  }
}
```

## Cost Estimates (10,000 active users)

**Monthly Costs**:

- Cloud Logging ingestion: $2.50 (5GB)
- Cloud Logging storage: $0.50 (150GB, 30 days)
- BigQuery storage: $1.00 (50GB)
- BigQuery queries: $0.50 (100GB scanned)
- Cloud Run: $0 (free tier)
- Cloud Scheduler: $0 (free tier)

**Total**: ~$4/month

**Free Tier Coverage** (initially):

- Cloud Logging: 50GB free
- BigQuery: 10GB storage + 1TB queries free
- Can operate at zero cost for early development

## Implementation Timeline

**Week 1**: Core Telemetry

- [ ] Event classes and batching
- [ ] Cloud Logging client
- [ ] Consent dialog UI
- [ ] Local testing

**Week 2**: BigQuery Integration

- [ ] Dataset and table creation
- [ ] Streaming insert client
- [ ] Health check queries
- [ ] Pipeline testing

**Week 3**: Crash Reporting

- [ ] Platform-specific handlers
- [ ] Stack trace capture
- [ ] Privacy sanitization
- [ ] Upload integration

**Week 4**: Rollout Automation

- [ ] Rollout controller service
- [ ] Cloud Run deployment
- [ ] Scheduler setup
- [ ] Alert configuration

**Week 5**: Dashboard

- [ ] BigQuery views
- [ ] Looker Studio dashboard
- [ ] Alert testing
- [ ] Documentation

## Testing Strategy

**Unit Tests**:

- Event serialization/deserialization
- Stack trace sanitization
- Decision tree logic
- Telemetry batching

**Integration Tests**:

- Cloud Logging ingestion
- BigQuery data pipeline
- Health check queries
- Rollout controller decisions

**Load Tests**:

- 10,000 concurrent events
- BigQuery query performance
- Cloud Run autoscaling

## Privacy Compliance

### GDPR Requirements

- ✅ Explicit consent before collection
- ✅ Clear explanation of data usage
- ✅ Right to access (data export API)
- ✅ Right to deletion (delete by session_id)
- ✅ Right to portability (JSON export)
- ✅ Data minimization (only collect necessary data)
- ✅ Regional data storage (EU → EU datacenter)

### Data Retention

- Crash reports: 90 days
- Update events: 90 days
- Rollout actions: 365 days (audit trail)
- Automatic deletion via partition expiration

## Next Steps

- Integrate with Priority 2 (Rollout Logic)
- Build client telemetry SDK
- Deploy monitoring infrastructure
- Implement Priority 4 (Client update checker)
