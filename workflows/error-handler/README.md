# ERROR_HANDLER

## Overview

**Version**: 2.0.0
**Purpose**: Zero-dependency, foundational error handling subflow that classifies errors, logs them, sends notifications, and provides recovery guidance.

The ERROR_HANDLER subflow provides a standardized, reliable error handling system that:
- Classifies errors into a 14-type taxonomy across 5 categories
- Generates unique, trackable error IDs
- Logs errors to dedicated Google Drive files (daily rotation)
- Sends email notifications with throttling to prevent spam
- Returns structured data for callers to make business decisions
- **Never touches business systems** (Master Tracker, analytics, other subflows)

### Key Features

- **Zero Dependencies**: Only depends on Gmail and Google Drive APIs - no other subflows
- **Universal Applicability**: Can handle errors from ANY subflow without circular dependencies
- **Graceful Degradation**: Classification always succeeds even if logging/email fails
- **Caller Responsibility**: Provides information; caller decides what to do
- **Persistent Throttling**: File-based throttle state survives workflow restarts

---

## Contract Specification

### Preconditions

- `error` object must be provided (for handle/classify operations)
- `error.message` must be a non-empty string
- `context` object must be provided (for handle/classify operations)
- `context.workflow_name` must be a non-empty string
- `context.stage` must be a non-empty string
- For `handle`: `notify` must be boolean if provided
- For `handle`: `recovery_preference` must be one of: `auto`, `retry`, `skip`, `abort`
- For `recover`: `error_id` must match format `ERR-YYYYMMDD-HHMMSS-{6chars}`
- For `recover`: `recovery_action` must be one of: `retry`, `skip`, `abort`, `use_fallback`

### Postconditions

- `success` = true for successful handling
- `error_id` is generated, unique, and in correct format
- `classification` contains: type, subtype, severity, recoverable
- `recovery_action` contains: action, wait_seconds (if retry), reason
- `tracker_update_data` populated if `context.topic_id` provided
- `recommended_steps` array is non-empty
- Error is logged to file (unless file write fails)
- Email sent if `notify=true` (unless email fails or throttled)
- For `classify`: No side effects (no logs, no emails)

### Invariants

- ERROR_HANDLER never modifies Master Tracker
- ERROR_HANDLER never calls other subflows
- Error log files are append-only
- Error IDs are globally unique
- Classification taxonomy remains consistent (14 types)
- All timestamps are ISO 8601 format (UTC)
- **Minimum Guarantee**: error_id, classification, recovery_action always returned

---

## Operations

### handle

Main entry point for error handling. Classifies error, logs to dedicated file, sends notification (optional), and returns structured data for caller to act upon.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | No | `"handle"` | Must be `"handle"` |
| error | Object | Yes | - | Error object from n8n |
| error.message | String | Yes | - | Error message text |
| error.code | String | No | - | Error code if available |
| error.stack | String | No | - | Stack trace if available |
| context | Object | Yes | - | Execution context |
| context.workflow_name | String | Yes | - | Name of parent workflow |
| context.stage | String | Yes | - | Pipeline stage identifier |
| context.topic_id | String | No | - | Topic/entry being processed |
| context.series | String | No | - | Content series (SFA/TL/CVC) |
| context.node_name | String | No | - | n8n node that failed |
| context.input_data | Object | No | - | Input that caused error |
| recovery_preference | String | No | `"auto"` | Override: `auto`, `retry`, `skip`, `abort` |
| notify | Boolean | No | `true` | Send email notification |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "error_id": "ERR-20260114-103000-abc123",
    "classification": {
      "type": "API_ERROR",
      "subtype": "RATE_LIMIT",
      "severity": "warning",
      "recoverable": true
    },
    "recovery_action": {
      "action": "retry_with_backoff",
      "wait_seconds": 60,
      "max_attempts": 3,
      "fallback_action": "notify_and_skip",
      "reason": "Rate limit typically clears after 60 seconds"
    },
    "notifications_sent": ["email"],
    "log_file": "/Analytics/Debug-Logs/error_logs/2026-01-14_errors.jsonl",
    "recommended_steps": [
      "Wait 60 seconds before retry",
      "If persistent after 3 attempts, check API status",
      "Error ID for reference: ERR-20260114-103000-abc123"
    ],
    "tracker_update_data": {
      "suggested_status": "Error",
      "error_message": "Rate limit exceeded. Retry after 60 seconds.",
      "error_id": "ERR-20260114-103000-abc123",
      "should_update": true,
      "timestamp": "2026-01-14T10:30:00Z"
    }
  },
  "metadata": {
    "executionId": "exec_abc123",
    "durationMs": 450,
    "timestamp": "2026-01-14T10:30:00Z",
    "version": "2.0.0"
  }
}
```

---

### classify

Classify an error without side effects (no logging, no notification). Useful for analysis or custom handling.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | Yes | - | Must be `"classify"` |
| error | Object | Yes | - | Error object to classify |
| error.message | String | Yes | - | Error message text |
| error.code | String | No | - | Error code if available |
| context | Object | Yes | - | Execution context |
| context.workflow_name | String | Yes | - | Name of parent workflow |
| context.stage | String | Yes | - | Pipeline stage identifier |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "classification": {
      "type": "FILE_ERROR",
      "subtype": "NOT_FOUND",
      "severity": "error",
      "recoverable": false
    },
    "suggested_recovery": "abort"
  },
  "metadata": {
    "executionId": "exec_def456",
    "durationMs": 89,
    "timestamp": "2026-01-14T10:35:00Z",
    "version": "2.0.0"
  }
}
```

---

### recover

Get recovery guidance for a previously handled error.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | Yes | - | Must be `"recover"` |
| error_id | String | Yes | - | Error ID from previous `handle` call |
| recovery_action | String | Yes | - | Action: `retry`, `skip`, `abort`, `use_fallback` |
| retry_context | Object | No | - | Modified parameters for retry |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "error_id": "ERR-20260114-103000-abc123",
    "recovery_action": "retry",
    "recovery_guidance": {
      "action": "retry",
      "error_id": "ERR-20260114-103000-abc123",
      "log_date": "2026-01-14",
      "recommended_wait_seconds": 0,
      "retry_parameters": {
        "use_fallback_model": true
      },
      "instructions": "Retry the operation immediately with the provided parameters"
    }
  },
  "metadata": {
    "executionId": "exec_ghi789",
    "durationMs": 234,
    "timestamp": "2026-01-14T10:40:00Z",
    "version": "2.0.0"
  }
}
```

---

## Error Classification Taxonomy

### 14 Error Types

| Type | Subtype | Severity | Recoverable | Default Action |
|------|---------|----------|-------------|----------------|
| API_ERROR | RATE_LIMIT | warning | Yes | retry_with_backoff (60s) |
| API_ERROR | AUTH_FAILED | critical | No | abort |
| API_ERROR | TIMEOUT | warning | Yes | retry (immediate) |
| API_ERROR | SERVER_ERROR | error | Yes | retry_with_backoff (5s) |
| FILE_ERROR | NOT_FOUND | error | No | abort |
| FILE_ERROR | PERMISSION_DENIED | error | No | abort |
| FILE_ERROR | QUOTA_EXCEEDED | critical | No | notify_and_abort |
| DATA_ERROR | VALIDATION_FAILED | error | No | skip |
| DATA_ERROR | PARSE_FAILED | error | Partial | retry or skip |
| CONFIG_ERROR | MISSING_CONFIG | critical | No | abort |
| CONFIG_ERROR | INVALID_CONFIG | error | No | abort |
| TRACKER_ERROR | UPDATE_FAILED | warning | Yes | retry |
| TRACKER_ERROR | ROW_NOT_FOUND | error | No | skip |
| UNKNOWN | - | error | No | notify_and_abort |

### Severity Levels

| Severity | Definition | Notification |
|----------|------------|--------------|
| warning | Temporary issue, likely to resolve | Optional (may throttle) |
| error | Significant issue requiring attention | Always |
| critical | System-level failure | Always (bypasses throttle) |

---

## Recovery Actions

| Action | Description | When Used |
|--------|-------------|-----------|
| retry | Re-execute immediately | Transient errors (timeouts) |
| retry_with_backoff | Re-execute after delay | Rate limits, server errors |
| skip | Continue without this item | Non-critical data errors |
| abort | Stop execution | Critical errors, auth failures |
| notify_and_skip | Alert then continue | Partial failures |
| notify_and_abort | Alert then stop | Critical failures |
| use_fallback | Switch to alternative | Service unavailable |

---

## Error Codes

ERROR_HANDLER's own error codes:

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| DATA_MISSING_REQUIRED | Required parameter not provided | Provide missing parameter |
| DATA_VALIDATION_FAILED | Parameter validation failed | Check parameter format |
| DATA_INVALID_TYPE | Parameter has wrong type | Use correct type |
| NOTIFICATION_FAILED | Email send failed | Continues gracefully |
| LOG_WRITE_FAILED | Drive write failed | Continues gracefully |

---

## Usage Examples

### Example 1: Basic Error Handling

```json
// Input
{
  "operation": "handle",
  "error": {
    "message": "Rate limit exceeded. Please retry after 60 seconds.",
    "code": "429"
  },
  "context": {
    "workflow_name": "Stage-2-Outline-Generation",
    "stage": "outline_generation",
    "topic_id": "TL_20260114_001",
    "series": "TL",
    "node_name": "Claude API Call"
  },
  "notify": true
}

// Output
{
  "success": true,
  "data": {
    "error_id": "ERR-20260114-103000-abc123",
    "classification": {
      "type": "API_ERROR",
      "subtype": "RATE_LIMIT",
      "severity": "warning",
      "recoverable": true
    },
    "recovery_action": {
      "action": "retry_with_backoff",
      "wait_seconds": 60,
      "max_attempts": 3,
      "fallback_action": "notify_and_skip",
      "reason": "Rate limit typically clears after 60 seconds"
    },
    "notifications_sent": ["email"],
    "log_file": "/Analytics/Debug-Logs/error_logs/2026-01-14_errors.jsonl",
    "recommended_steps": [...],
    "tracker_update_data": {
      "suggested_status": "Error",
      "error_message": "Rate limit exceeded. Please retry after 60 seconds.",
      "error_id": "ERR-20260114-103000-abc123",
      "should_update": true,
      "timestamp": "2026-01-14T10:30:00Z"
    }
  },
  "metadata": {...}
}
```

### Example 2: Classification Only

```json
// Input
{
  "operation": "classify",
  "error": {
    "message": "File not found: /Content/3-Drafts/SFA/missing.md"
  },
  "context": {
    "workflow_name": "DRIVE_FILE_MANAGER",
    "stage": "file_read"
  }
}

// Output
{
  "success": true,
  "data": {
    "classification": {
      "type": "FILE_ERROR",
      "subtype": "NOT_FOUND",
      "severity": "error",
      "recoverable": false
    },
    "suggested_recovery": "abort"
  },
  "metadata": {...}
}
```

### Example 3: Caller Pattern with Tracker Update

```javascript
// In parent workflow
try {
  const result = await someOperation();
} catch (error) {
  // Call ERROR_HANDLER
  const eh = await $runWorkflow('ERROR_HANDLER', {
    operation: 'handle',
    error: {
      message: error.message,
      code: error.code,
      stack: error.stack
    },
    context: {
      workflow_name: 'Stage-2-Outline-Generation',
      stage: 'outline_generation',
      topic_id: topicId,
      series: 'TL'
    }
  });

  // Caller decides: update tracker?
  if (eh.data.tracker_update_data.should_update) {
    await $runWorkflow('TRACKER_UPDATE', {
      sheet_name: 'TL-Tracker',
      entry_id: topicId,
      updates: {
        Status: eh.data.tracker_update_data.suggested_status,
        Error_Message: eh.data.tracker_update_data.error_message,
        Error_ID: eh.data.tracker_update_data.error_id
      }
    });
  }

  // Caller decides: retry?
  if (eh.data.recovery_action.action === 'retry') {
    await sleep(eh.data.recovery_action.wait_seconds * 1000);
    return retry();
  }
}
```

### Example 4: Disable Notifications

```json
// Input - notify: false prevents email
{
  "operation": "handle",
  "error": {
    "message": "Validation failed for input data"
  },
  "context": {
    "workflow_name": "Data-Processor",
    "stage": "validation"
  },
  "notify": false
}

// Output - notifications_sent will be empty
{
  "success": true,
  "data": {
    "error_id": "ERR-20260114-110000-xyz789",
    "notifications_sent": [],
    ...
  }
}
```

---

## Notification Throttling

### Throttle Rules

| Rule | Limit | Purpose |
|------|-------|---------|
| Same error type + topic | 1 per 15 minutes | Prevent spam for recurring errors |
| Overall rate limit | 20 per hour | Prevent inbox flooding |
| Critical errors | Always notify | Never throttle critical issues |

### Throttle File Location

```
/Analytics/Debug-Logs/error_logs/_notification_throttle.json
```

This file persists throttle state across workflow restarts.

---

## Error Log Files

### Location

```
/Analytics/Debug-Logs/error_logs/{YYYY-MM-DD}_errors.jsonl
```

Example: `/Analytics/Debug-Logs/error_logs/2026-01-14_errors.jsonl`

### Format

JSON Lines (one JSON object per line):

```json
{"error_id":"ERR-20260114-103000-abc123","timestamp":"2026-01-14T10:30:00Z","classification":{"type":"API_ERROR","subtype":"RATE_LIMIT","severity":"warning","recoverable":true},"error":{"message":"Rate limit exceeded","code":"429","stack":null},"context":{"workflow_name":"Stage-2","stage":"outline","topic_id":"TL_001"},"recovery_action":{"action":"retry_with_backoff","wait_seconds":60},"notification_sent":true,"notification_email":"tal.horowitz@yourmovetp.com"}
```

---

## Dependencies

### Credentials Required

- **Gmail OAuth2**: For sending email notifications
- **Google Drive OAuth2**: For writing error log files and throttle state

### External Services

- Gmail API
- Google Drive API

### Other Subflows

**None** - ERROR_HANDLER has zero dependencies on other subflows. This ensures it can handle errors from ANY subflow without circular dependencies.

### Google Drive Folder Setup

Create this folder structure in Google Drive:

```
/Analytics/
  /Debug-Logs/
    /error_logs/
```

ERROR_HANDLER will create daily log files in this folder.

---

## Testing

### Unit Tests

- Classify rate limit error (429) -> API_ERROR/RATE_LIMIT
- Classify file not found -> FILE_ERROR/NOT_FOUND
- Classify auth error (401) -> severity: critical
- Classify unknown error -> type: UNKNOWN
- Generate error ID format: ERR-YYYYMMDD-HHMMSS-{6}
- Error ID uniqueness (1000 IDs)
- Recovery for recoverable error -> retry
- Recovery for non-recoverable -> abort
- Tracker update data with topic_id
- Tracker update skip without topic_id
- Recommended steps generation
- Notification flag (notify: false)
- Recovery preference override

### Error Handling Tests

- Email send failure -> continues gracefully
- File write failure -> continues gracefully
- Complete failure (both) -> returns classification
- Invalid recovery action -> error response
- Missing required field -> validation error
- Invalid error_id format -> validation error

### Integration Tests

- Full error handling flow
- Email notification delivery
- Error log file writing
- Daily log rotation
- Notification throttling
- Concurrent error handling

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | 2026-01-14 | Initial release with three operations, 14 error types, file-based throttling, and graceful degradation |

---

## Architecture Notes

### Why Zero Dependencies?

ERROR_HANDLER is designed as a foundational subflow that can handle errors from ANY other subflow, including:
- TRACKER_UPDATE (if it fails, ERROR_HANDLER can still work)
- EMAIL_NOTIFIER (if it exists, errors from it can be handled)
- ANALYTICS_LOGGER (if it exists, errors from it can be handled)

This eliminates circular dependency risks and ensures error handling always works.

### Separation of Concerns

ERROR_HANDLER provides **information** (classification, recommendations):
- What type of error occurred
- How severe it is
- What recovery action is recommended
- What data to update in trackers

The **caller makes decisions**:
- Whether to actually update the tracker
- Whether to retry or abort
- Whether to log additional analytics
- How to handle fallback scenarios

### Graceful Degradation

Even if both email and logging fail, ERROR_HANDLER always returns:
- `error_id` (generated locally)
- `classification` (computed locally)
- `recovery_action` (computed locally)
- `tracker_update_data` (computed locally)
- `recommended_steps` (computed locally)

This ensures error handling never completely fails.

---

*End of README*
