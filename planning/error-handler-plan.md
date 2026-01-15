# ERROR_HANDLER Implementation Plan

**Version:** 2.0.0
**Date:** January 14, 2026
**Status:** COMPLETE

---

## 1. Summary of Requirements Understood

The ERROR_HANDLER is a **zero-dependency, foundational error handling subflow** that:

1. **Classifies errors** into a standardized taxonomy (14 error types across 5 categories)
2. **Generates unique error IDs** with format `ERR-YYYYMMDD-HHMMSS-{6chars}`
3. **Logs errors** to dedicated Google Drive log files (daily rotation)
4. **Sends email notifications** via Gmail/SMTP for critical/important errors
5. **Returns structured data** for callers to make business decisions
6. **Never touches business systems** (Master Tracker, analytics, other subflows)
7. **Works independently** even when all other systems fail

### Key Design Goals

- **Zero circular dependencies** - Can handle errors from any subflow
- **Maximum reliability** - Minimal dependencies (only Gmail + Google Drive)
- **Separation of concerns** - Provides information, caller makes decisions
- **Graceful degradation** - Classification always succeeds even if logging/email fails
- **Universal applicability** - Every subflow can use ERROR_HANDLER

### Three Operations

| Operation | Purpose | Side Effects |
|-----------|---------|--------------|
| `handle` | Complete error handling (classify, log, notify, return data) | Yes (log + email) |
| `classify` | Classification only | None |
| `recover` | Attempt recovery for previously handled error | Yes (log) |

---

## 2. Design by Contract Specification

### 2.1 Preconditions

| ID | Precondition | Validation Method |
|----|--------------|-------------------|
| PRE-01 | `error` object must be provided | Input validation |
| PRE-02 | `error.message` must be a non-empty string | Input validation |
| PRE-03 | `context` object must be provided | Input validation |
| PRE-04 | `context.workflow_name` must be a non-empty string | Input validation |
| PRE-05 | `context.stage` must be a non-empty string | Input validation |
| PRE-06 | For `handle`: `notify` must be boolean if provided | Type validation |
| PRE-07 | For `handle`: `recovery_preference` must be one of: `auto`, `retry`, `skip`, `abort` | Enum validation |
| PRE-08 | For `recover`: `error_id` must match format `ERR-YYYYMMDD-HHMMSS-{6chars}` | Regex validation |
| PRE-09 | For `recover`: `recovery_action` must be one of: `retry`, `skip`, `abort`, `use_fallback` | Enum validation |

### 2.2 Postconditions

| ID | Postcondition | Verification |
|----|---------------|--------------|
| POST-01 | `success` = true for successful handling | Response check |
| POST-02 | `error_id` is generated, unique, and in correct format | Format validation |
| POST-03 | `classification` contains: type, subtype, severity, recoverable | Field presence |
| POST-04 | `recovery_action` contains: action, wait_seconds (if retry) | Field presence |
| POST-05 | `tracker_update_data` populated if `context.topic_id` provided | Conditional check |
| POST-06 | `recommended_steps` array is non-empty | Array length check |
| POST-07 | Error is logged to file (unless file write fails) | Log verification |
| POST-08 | Email sent if `notify=true` (unless email fails) | Email verification |
| POST-09 | For `classify`: No side effects (no logs, no emails) | Side effect check |
| POST-10 | For `recover`: Recovery attempt is logged | Log verification |

### 2.3 Invariants

| ID | Invariant |
|----|-----------|
| INV-01 | ERROR_HANDLER never modifies Master Tracker |
| INV-02 | ERROR_HANDLER never calls other subflows (except Gmail/Drive APIs) |
| INV-03 | Error log files are append-only (never modified or deleted) |
| INV-04 | Error IDs are globally unique |
| INV-05 | Classification taxonomy remains consistent (14 types) |
| INV-06 | All timestamps are ISO 8601 format (UTC) |
| INV-07 | Minimum guarantee: error_id, classification, recovery_action always returned |

---

## 3. Proposed Node Sequence

### 3.1 High-Level Workflow Structure

```
+------------------------------------------------------------------------------+
|                         ERROR_HANDLER WORKFLOW                                |
+------------------------------------------------------------------------------+
|                                                                               |
|  [Execute Workflow Trigger] --> [Start Timer] --> [Validate Input]           |
|                                                        |                      |
|                                                        v                      |
|                                                [Operation Router]             |
|                                                    |   |   |                  |
|                      +----------------------------+   |   +------------+     |
|                      |                                |                |      |
|                      v                                v                v      |
|                  [handle]                       [classify]        [recover]   |
|                      |                                |                |      |
|                      v                                |                |      |
|  +-------------------+-------------------+            |                |      |
|  |                   |                   |            |                |      |
|  v                   v                   v            |                |      |
| [Generate ID]  [Classify]  [Determine Recovery]      |                |      |
|  |                   |                   |            |                |      |
|  +-------------------+-------------------+            |                |      |
|                      |                                |                |      |
|                      v                                |                |      |
|              [Build Core Response]                    |                |      |
|                      |                                |                |      |
|                      v                                |                |      |
|         +------------------------+                    |                |      |
|         |                        |                    |                |      |
|         v                        v                    |                |      |
|  [Should Notify?]         [Should Log?]               |                |      |
|     |       |                |       |                |                |      |
|     v       v                v       v                |                |      |
| [Email] [Skip]          [Write] [Skip]                |                |      |
|     |       |                |       |                |                |      |
|     +-------+                +-------+                |                |      |
|         |                        |                    |                |      |
|         v                        v                    v                v      |
|         +------------------------+--------------------+----------------+      |
|                                  |                                            |
|                                  v                                            |
|                        [Format Final Response]                                |
|                                  |                                            |
|                                  v                                            |
|                           [Return Response]                                   |
+------------------------------------------------------------------------------+
```

### 3.2 Detailed Node Sequence

#### Entry Point (Shared by all operations)

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 1 | Execute Workflow Trigger | Trigger | Receives input from parent workflow |
| 2 | Start Timer | Code | Captures `startTime = Date.now()` |
| 3 | Validate Input Parameters | Code | Validates required fields, returns `DATA_MISSING_REQUIRED` if invalid |
| 4 | Operation Router | Switch | Routes to: `handle`, `classify`, or `recover` |

#### Operation: handle (Main Path)

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 5 | Generate Error ID | Code | Creates `ERR-YYYYMMDD-HHMMSS-{uuid6}` |
| 6 | Classify Error | Code | Pattern matches to taxonomy (14 types) |
| 7 | Determine Recovery Action | Code | Maps classification to recovery strategy |
| 8 | Prepare Tracker Update Data | Code | Builds suggested tracker fields (not executed) |
| 9 | Generate Recommended Steps | Code | Creates error-specific guidance array |
| 10 | Build Core Response | Code | Assembles main response object |
| 11 | Check Notify Flag | IF | Branches on `notify` parameter |
| 12 | Check Notification Throttle | Code | Prevents email spam (15min/same error, 20/hour limit) |
| 13 | Format Email | Code | Creates subject/body from template |
| 14 | Send Email | Gmail | Sends notification email |
| 15 | Handle Email Result | Code | Captures success/failure, continues either way |
| 16 | Build Log Entry | Code | Formats JSONL log entry |
| 17 | Determine Log File Path | Code | Creates `/Analytics/Debug-Logs/error_logs/{YYYY-MM-DD}_errors.jsonl` |
| 18 | Append to Log File | Google Drive | Appends JSONL entry to daily log |
| 19 | Handle Log Result | Code | Captures success/failure, continues either way |
| 20 | Merge Results | Merge | Combines all paths |
| 21 | Format Final Response | Code | Adds metadata, duration, notifications_sent |
| 22 | Return Response | Code | Returns to caller |

#### Operation: classify (Lightweight Path)

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 23 | Classify Error (Shared) | Code | Same classification logic |
| 24 | Determine Suggested Recovery | Code | Suggests recovery without side effects |
| 25 | Build Classify Response | Code | Returns classification only (no log search) |

#### Operation: recover

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 27 | Validate Error ID Format | Code | Checks `ERR-YYYYMMDD-HHMMSS-{6}` format |
| 28 | Read Error from Log | Google Drive | Retrieves original error details |
| 29 | Validate Recovery Action | Code | Checks action is valid for error type |
| 30 | Execute Recovery | Code | Returns structured recovery guidance |
| 31 | Log Recovery Attempt | Google Drive | Appends recovery attempt to log |
| 32 | Build Recover Response | Code | Returns recovery result |

#### Error Handling (Internal)

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 33 | Internal Error Catcher | Code | Catches ERROR_HANDLER's own failures |
| 34 | Build Degraded Response | Code | Returns minimum guarantee response |

---

## 4. Error Handling Approach

### 4.1 Error Classification Taxonomy (14 Types)

| Type | Subtype | Severity | Recoverable | Default Action |
|------|---------|----------|-------------|----------------|
| API_ERROR | RATE_LIMIT | warning | Yes | retry_with_backoff (60s) |
| API_ERROR | AUTH_FAILED | critical | No | abort |
| API_ERROR | TIMEOUT | warning | Yes | retry (immediate) |
| API_ERROR | SERVER_ERROR | error | Yes | retry_with_backoff (5s) |
| FILE_ERROR | NOT_FOUND | error | No | abort |
| FILE_ERROR | PERMISSION_DENIED | error | No | abort |
| FILE_ERROR | QUOTA_EXCEEDED | critical | No | abort |
| DATA_ERROR | VALIDATION_FAILED | error | No | skip |
| DATA_ERROR | PARSE_FAILED | error | Partial | retry or skip |
| CONFIG_ERROR | MISSING_CONFIG | critical | No | abort |
| CONFIG_ERROR | INVALID_CONFIG | error | No | abort |
| TRACKER_ERROR | UPDATE_FAILED | warning | Yes | retry |
| TRACKER_ERROR | ROW_NOT_FOUND | error | No | skip |
| UNKNOWN | - | error | No | abort |

### 4.2 Classification Algorithm

```
Priority 1: Check error.code against known codes
Priority 2: Pattern match error.message against keywords
Priority 3: Fallback to UNKNOWN type
```

**Pattern Matching Keywords:**

| Pattern | Classification |
|---------|---------------|
| "429", "rate limit" | API_ERROR / RATE_LIMIT |
| "401", "unauthorized", "authentication" | API_ERROR / AUTH_FAILED |
| "timeout", "timed out" | API_ERROR / TIMEOUT |
| "500", "502", "503", "server error" | API_ERROR / SERVER_ERROR |
| "not found", "does not exist" | FILE_ERROR / NOT_FOUND |
| "permission denied", "access denied", "forbidden" | FILE_ERROR / PERMISSION_DENIED |
| "quota exceeded", "storage full" | FILE_ERROR / QUOTA_EXCEEDED |
| "validation failed", "invalid data" | DATA_ERROR / VALIDATION_FAILED |
| "parse", "json", "syntax error" | DATA_ERROR / PARSE_FAILED |
| "config" + "not found"/"missing" | CONFIG_ERROR / MISSING_CONFIG |
| "config" + "invalid"/"malformed" | CONFIG_ERROR / INVALID_CONFIG |
| "tracker" + "update failed" | TRACKER_ERROR / UPDATE_FAILED |
| "tracker" + "not found" | TRACKER_ERROR / ROW_NOT_FOUND |

### 4.3 ERROR_HANDLER's Own Error Codes

| Error Code | Trigger | Recovery |
|------------|---------|----------|
| CLASSIFICATION_FAILED | Classification logic error | Use UNKNOWN type |
| NOTIFICATION_FAILED | Email send failed | Log warning, continue |
| LOG_WRITE_FAILED | Drive write failed | Log to console, continue |
| INVALID_RECOVERY_ACTION | Unknown action requested | Return error with valid options |

### 4.4 Graceful Degradation Priority

```
Priority 1 (Always succeeds): error_id, classification, recovery_action
Priority 2 (High): Write to error log file
Priority 3 (Lower): Send email notification
```

**Minimum Guarantee:** Even if both email and file logging fail, ERROR_HANDLER always returns:
- error_id
- classification
- recovery_action
- tracker_update_data
- recommended_steps

---

## 5. Input/Output Schema

### 5.1 Operation: handle - Input

```json
{
  "operation": "handle",
  "error": {
    "message": "string (required)",
    "code": "string (optional)",
    "stack": "string (optional)"
  },
  "context": {
    "workflow_name": "string (required)",
    "stage": "string (required)",
    "topic_id": "string (optional)",
    "series": "string (optional)",
    "node_name": "string (optional)",
    "input_data": "object (optional)"
  },
  "recovery_preference": "string (optional, default: 'auto')",
  "notify": "boolean (optional, default: true)"
}
```

### 5.2 Operation: handle - Success Output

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
      "Consider switching to alternative model if rate limits continue"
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

### 5.3 Operation: classify - Input

```json
{
  "operation": "classify",
  "error": {
    "message": "string (required)",
    "code": "string (optional)"
  },
  "context": {
    "workflow_name": "string (required)",
    "stage": "string (required)"
  }
}
```

### 5.4 Operation: classify - Output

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

Note: `classify` does not search for related errors - it only performs local classification.

### 5.5 Operation: recover - Input

```json
{
  "operation": "recover",
  "error_id": "ERR-20260114-103000-abc123",
  "recovery_action": "retry",
  "retry_context": {
    "use_fallback_model": true,
    "reduce_token_count": true
  }
}
```

### 5.6 Operation: recover - Output

```json
{
  "success": true,
  "data": {
    "error_id": "ERR-20260114-103000-abc123",
    "recovery_action": "retry",
    "recovery_guidance": {
      "original_error_type": "API_ERROR",
      "original_error_subtype": "RATE_LIMIT",
      "recommended_wait_seconds": 60,
      "retry_parameters": {
        "use_fallback_model": true,
        "reduce_token_count": true
      }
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

### 5.7 Standard Error Response

```json
{
  "success": false,
  "error": {
    "errorCode": "DATA_MISSING_REQUIRED",
    "errorMessage": "Missing required parameter: error.message",
    "errorDetails": {
      "parameter": "error.message",
      "operation": "handle"
    }
  },
  "metadata": {
    "executionId": "exec_error_xyz",
    "durationMs": 50,
    "timestamp": "2026-01-14T10:30:05Z",
    "version": "2.0.0"
  }
}
```

---

## 6. Error Log File Format

### 6.1 File Location

```
/Analytics/Debug-Logs/error_logs/{YYYY-MM-DD}_errors.jsonl
```

Example: `/Analytics/Debug-Logs/error_logs/2026-01-14_errors.jsonl`

### 6.2 Log Entry Structure (JSONL)

```json
{
  "error_id": "ERR-20260114-103000-abc123",
  "timestamp": "2026-01-14T10:30:00Z",
  "classification": {
    "type": "API_ERROR",
    "subtype": "RATE_LIMIT",
    "severity": "warning",
    "recoverable": true
  },
  "error": {
    "message": "Rate limit exceeded. Please retry after 60 seconds.",
    "code": "API_RATE_LIMIT",
    "stack": "Error: Rate limit exceeded\n  at anthropicAPI.call..."
  },
  "context": {
    "workflow_name": "Stage-2-Outline-Generation",
    "stage": "outline_generation",
    "topic_id": "TL_20260114_001",
    "series": "TL",
    "node_name": "Claude API Call",
    "input_data": {
      "prompt_length": 4500,
      "model": "claude-sonnet-4-5-20250929"
    }
  },
  "recovery_action": {
    "action": "retry_with_backoff",
    "wait_seconds": 60,
    "max_attempts": 3
  },
  "notification_sent": true,
  "notification_email": "tal.horowitz@yourmovetp.com"
}
```

---

## 7. Email Notification Configuration

### 7.1 Email Template

**Subject:** `[Content Pipeline] ERROR: {classification.type} - {context.stage}`

**Body:**
```
ERROR NOTIFICATION
==================

Error ID: {error_id}
Type: {classification.type} - {classification.subtype}
Severity: {classification.severity}
Recoverable: {classification.recoverable}

CONTEXT
-------
Workflow: {context.workflow_name}
Stage: {context.stage}
Topic ID: {context.topic_id}
Series: {context.series}
Node: {context.node_name}

ERROR DETAILS
-------------
{error.message}

{error.stack (first 5 lines)}

RECOVERY ACTION
---------------
Action: {recovery_action.action}
Wait Time: {recovery_action.wait_seconds} seconds
Max Attempts: {recovery_action.max_attempts}
Fallback: {recovery_action.fallback_action}

RECOMMENDED STEPS
-----------------
1. {step1}
2. {step2}
3. {step3}

ERROR LOG
---------
{log_file}

Timestamp: {timestamp}
```

### 7.2 Notification Throttling Rules

| Rule | Limit | Purpose |
|------|-------|---------|
| Same error type + topic | 1 per 15 minutes | Prevent spam for recurring errors |
| Overall rate limit | 20 per hour | Prevent inbox flooding |
| Critical errors | Always notify | Never throttle critical issues |

### 7.3 Throttle Implementation (File-Based)

Throttle state persisted to: `/Analytics/Debug-Logs/error_logs/_notification_throttle.json`

```javascript
async function shouldSendNotification(classification, context, driveApi) {
  // Always send for critical
  if (classification.severity === 'critical') return true;

  // Load throttle state from file
  let throttleState = await loadThrottleState(driveApi);
  const now = Date.now();
  const currentHour = new Date().toISOString().substring(0, 13); // "2026-01-14T10"

  // Reset hourly count if new hour
  if (throttleState.hourlyCount.hour !== currentHour) {
    throttleState.hourlyCount = { hour: currentHour, count: 0 };
  }

  // Check same error type + topic limit (15 min)
  const cacheKey = `${classification.type}_${context.topic_id || 'no_topic'}`;
  const lastSent = throttleState.recentNotifications[cacheKey];
  if (lastSent && (now - lastSent) < 15 * 60 * 1000) {
    return false;
  }

  // Check hourly limit (20/hour)
  if (throttleState.hourlyCount.count >= 20) return false;

  // Update and save throttle state
  throttleState.recentNotifications[cacheKey] = now;
  throttleState.hourlyCount.count++;
  throttleState.lastUpdated = new Date().toISOString();
  await saveThrottleState(driveApi, throttleState);

  return true;
}
```

---

## 8. Testing Checklist

### 8.1 Unit Tests (14 tests)

| Test ID | Test Name | Input | Expected Output |
|---------|-----------|-------|-----------------|
| EH-U01 | Classify rate limit error | 429 error code | `type: API_ERROR, subtype: RATE_LIMIT` |
| EH-U02 | Classify file not found | File error message | `type: FILE_ERROR, subtype: NOT_FOUND` |
| EH-U03 | Classify auth error | 401 error code | `severity: critical` |
| EH-U04 | Classify unknown error | Unrecognized error | `type: UNKNOWN` |
| EH-U05 | Generate error ID format | Any error | Format: `ERR-YYYYMMDD-HHMMSS-{6}` |
| EH-U06 | Error ID uniqueness | Generate 1000 IDs | All unique |
| EH-U07 | Recovery for recoverable | Rate limit error | `action: retry` |
| EH-U08 | Recovery for non-recoverable | Auth error | `action: abort` |
| EH-U09 | Tracker update data prep | Error with topic_id | All fields present |
| EH-U10 | Tracker update skip | Error without topic_id | `should_update: false` |
| EH-U11 | Context preservation | Full context provided | No data loss |
| EH-U12 | Recommended steps | Any classified error | Non-empty array |
| EH-U13 | Notification flag | `notify: false` | `notifications_sent: []` |
| EH-U14 | Recovery preference override | `recovery_preference: skip` | Override applied |

### 8.2 Error Handling Tests (7 tests)

| Test ID | Test Name | Input | Expected Output |
|---------|-----------|-------|-----------------|
| EH-E01 | Email send failure | Invalid SMTP config | Continues, logs failure |
| EH-E02 | File write failure | Drive permission error | Continues, logs failure |
| EH-E03 | Complete failure | Email AND file fail | Returns classification |
| EH-E04 | Invalid recovery action | Unknown action | `INVALID_RECOVERY_ACTION` |
| EH-E05 | Missing required field | No error.message | Validation error |
| EH-E06 | Invalid error_id format | Bad format in recover | `INVALID_ERROR_ID` |
| EH-E07 | Error_id not found | Non-existent ID | `ERROR_NOT_FOUND` |

### 8.3 Error Type Coverage Tests (14 tests)

| Test ID | Error Type | Subtype |
|---------|------------|---------|
| EH-ET01 | API_ERROR | RATE_LIMIT |
| EH-ET02 | API_ERROR | AUTH_FAILED |
| EH-ET03 | API_ERROR | TIMEOUT |
| EH-ET04 | API_ERROR | SERVER_ERROR |
| EH-ET05 | FILE_ERROR | NOT_FOUND |
| EH-ET06 | FILE_ERROR | PERMISSION_DENIED |
| EH-ET07 | FILE_ERROR | QUOTA_EXCEEDED |
| EH-ET08 | DATA_ERROR | VALIDATION_FAILED |
| EH-ET09 | DATA_ERROR | PARSE_FAILED |
| EH-ET10 | CONFIG_ERROR | MISSING_CONFIG |
| EH-ET11 | CONFIG_ERROR | INVALID_CONFIG |
| EH-ET12 | TRACKER_ERROR | UPDATE_FAILED |
| EH-ET13 | TRACKER_ERROR | ROW_NOT_FOUND |
| EH-ET14 | UNKNOWN | - |

### 8.4 Integration Tests (12 tests)

| Test ID | Test Name | Description |
|---------|-----------|-------------|
| EH-I01 | Full error handling flow | Error -> handle -> log -> notify |
| EH-I02 | Email notification | Real SMTP send |
| EH-I03 | Error log file writing | Write to Drive |
| EH-I04 | Daily log rotation | Errors across midnight |
| EH-I05 | Caller uses tracker data | ERROR_HANDLER -> caller -> TRACKER_UPDATE |
| EH-I06 | Concurrent error handling | Multiple simultaneous errors |
| EH-I07 | Classify operation | No side effects |
| EH-I08 | Recover operation | Recovery guidance returned |
| EH-I09 | Independence test | Works when tracker unavailable |
| EH-I10 | No circular dependency | No infinite loops |
| EH-I11 | Notification throttling | Rate limits respected |
| EH-I12 | Pattern integration | Full stage workflow with errors |

### 8.5 Performance Tests (5 tests)

| Test ID | Test Name | Target |
|---------|-----------|--------|
| EH-P01 | Classification speed | < 50ms |
| EH-P02 | Full handling speed | < 500ms |
| EH-P03 | Concurrent throughput | 100 errors/second |
| EH-P04 | Log file write speed | < 100ms |
| EH-P05 | Email send speed | < 2000ms |

---

## 9. Version Information

| Attribute | Value |
|-----------|-------|
| Version | 2.0.0 |
| Workflow Name | ERROR_HANDLER |
| Folder Name | error-handler |
| File Path | `/workflows/error-handler/workflow.json` |

---

## 10. Implementation Approach

### Phase 1: Core Structure (Entry Point + Routing)

1. Create workflow with Execute Workflow Trigger
2. Add input validation node (check required fields)
3. Add operation router (Switch node)
4. Create success/error response builder templates
5. Implement start timer and duration tracking

**Nodes:** 1-4, 21-22

### Phase 2: Error ID Generation and Classification

1. Implement error ID generation (`ERR-YYYYMMDD-HHMMSS-{uuid6}`)
2. Implement classification algorithm (pattern matching)
3. Test all 14 error types are correctly classified
4. Handle edge cases and unknown errors

**Nodes:** 5-6

### Phase 3: Recovery Action Determination

1. Implement recovery action mapping from classification
2. Support `recovery_preference` override
3. Implement all 7 recovery action types:
   - retry
   - retry_with_backoff
   - skip
   - abort
   - notify_and_skip
   - notify_and_abort
   - use_fallback

**Nodes:** 7

### Phase 4: Tracker Update Data and Recommended Steps

1. Implement tracker_update_data preparation
2. Implement recommended_steps generation (per error type)
3. Build core response object assembly

**Nodes:** 8-10

### Phase 5: Email Notification

1. Implement notification throttle checking
2. Create email template formatter
3. Add Gmail node for sending
4. Handle email failures gracefully (continue on failure)
5. Track notifications_sent in response

**Nodes:** 11-15

### Phase 6: Error Logging

1. Implement JSONL log entry builder
2. Implement daily log file path generation
3. Add Google Drive append operation
4. Handle log write failures gracefully
5. Ensure log folder exists in Drive

**Nodes:** 16-19

### Phase 7: Classify Operation (Lightweight Path)

1. Route classify operation through Switch
2. Reuse classification logic
3. Skip logging and notification
4. Return classification-only response

**Nodes:** 23-26

### Phase 8: Recover Operation

1. Implement error_id format validation
2. Implement log file reading to retrieve error details
3. Implement recovery action validation
4. Return recovery guidance
5. Log recovery attempt

**Nodes:** 27-32

### Phase 9: Internal Error Handling

1. Add try-catch around all major code nodes
2. Implement graceful degradation
3. Ensure minimum guarantee always returned
4. Handle ERROR_HANDLER's own error codes

**Nodes:** 33-34

### Phase 10: Testing and Documentation

1. Run all unit tests
2. Run all error handling tests
3. Run all integration tests
4. Create README.md
5. Export final workflow.json

---

## 11. Dependencies and Prerequisites

### 11.1 Credentials Required

| Credential | Purpose | n8n Credential Type |
|------------|---------|---------------------|
| Gmail OAuth2 | Send email notifications | Gmail OAuth2 |
| Google Drive OAuth2 | Write error log files | Google Drive OAuth2 |

### 11.2 Google Drive Folder Setup

Create folder structure:
```
/Analytics/
  /Debug-Logs/
    /error_logs/
```

The subflow will create daily log files in this folder.

### 11.3 Gmail Configuration

- Email notifications sent from configured Gmail account
- Recipient: `tal.horowitz@yourmovetp.com` (configurable)

### 11.4 No Subflow Dependencies

ERROR_HANDLER has **zero dependencies** on other subflows. It only uses:
- Gmail/SMTP API (native n8n node)
- Google Drive API (native n8n node)

This ensures ERROR_HANDLER can handle errors from ANY subflow without circular dependencies.

---

## 12. Key Implementation Notes

### 12.1 Error ID Generation

```javascript
function generateErrorId() {
  const now = new Date();
  const date = now.toISOString().split('T')[0].replace(/-/g, '');
  const time = now.toISOString().split('T')[1].substring(0, 8).replace(/:/g, '');
  const uuid = crypto.randomUUID().substring(0, 6);
  return `ERR-${date}-${time}-${uuid}`;
}
// Example: ERR-20260114-103000-a1b2c3
```

### 12.2 Classification Implementation Priority

1. Check `error.code` first (most reliable)
2. Pattern match `error.message` (fallback)
3. Default to UNKNOWN (last resort)

### 12.3 Caller Pattern

```javascript
// Parent workflow usage pattern
try {
  const result = await someOperation();
} catch (error) {
  const eh = await callSubflow('ERROR_HANDLER', {
    operation: 'handle',
    error: { message: error.message, code: error.code, stack: error.stack },
    context: { workflow_name: 'MyWorkflow', stage: 'processing' }
  });

  // Caller decides what to do
  if (eh.data.tracker_update_data.should_update) {
    await callSubflow('TRACKER_UPDATE', eh.data.tracker_update_data);
  }

  if (eh.data.recovery_action.action === 'retry') {
    await sleep(eh.data.recovery_action.wait_seconds * 1000);
    return retry();
  }
}
```

### 12.4 Graceful Degradation Strategy

```
TRY send email notification
  ON FAILURE: Log warning, set notifications_sent = []

TRY write to error log file
  ON FAILURE: Log to console, set log_file = null

ALWAYS RETURN:
  - error_id (generated locally)
  - classification (computed locally)
  - recovery_action (computed locally)
  - tracker_update_data (computed locally)
  - recommended_steps (computed locally)
```

---

## 13. Deliverables

| File | Description |
|------|-------------|
| `/workflows/error-handler/workflow.json` | Main ERROR_HANDLER workflow |
| `/workflows/error-handler/README.md` | Comprehensive documentation |
| `/workflows/error-handler/test-workflow.json` | Test workflow (optional) |

---

## 14. Design Decisions (Confirmed)

| Question | Decision |
|----------|----------|
| Email recipient | Hardcoded to `tal.horowitz@yourmovetp.com` |
| Throttle storage | File-based (persistent across restarts) |
| Log retention | Separate responsibility (not handled by ERROR_HANDLER) |
| Related errors search | No - `classify` operation does not search log files |

### 14.1 Throttle File Implementation

Throttle state stored in Google Drive:
```
/Analytics/Debug-Logs/error_logs/_notification_throttle.json
```

Structure:
```json
{
  "lastUpdated": "2026-01-14T10:30:00Z",
  "recentNotifications": {
    "API_ERROR_TL_20260114_001": 1705234200000,
    "FILE_ERROR_SFA_20260114_002": 1705234100000
  },
  "hourlyCount": {
    "hour": "2026-01-14T10",
    "count": 5
  }
}
```

### 14.2 Simplified Classify Operation

The `classify` operation returns:
- `classification` (type, subtype, severity, recoverable)
- `suggested_recovery` (recommended action)
- `related_errors`: [] (empty array - no log search)

---

*End of Implementation Plan*

**Status:** COMPLETE

## 15. Completion Summary

**Implementation Complete** - January 14, 2026

All phases have been completed:
- [x] Phase 1: Core Structure (Entry + Routing)
- [x] Phase 2: Error ID Generation + Classification
- [x] Phase 3: Recovery Action Determination
- [x] Phase 4: Tracker Update Data + Recommended Steps
- [x] Phase 5: Email Notification (with throttling)
- [x] Phase 6: Error Logging (daily JSONL files)
- [x] Phase 7: Classify Operation
- [x] Phase 8: Recover Operation
- [x] Phase 9: Internal Error Handling
- [x] Phase 10: Documentation

**Deliverables:**
- `/workflows/error-handler/workflow.json` - Main ERROR_HANDLER workflow
- `/workflows/error-handler/README.md` - Comprehensive documentation
- `/workflows/error-handler/test-workflow.json` - Test wrapper workflow (TEST_ERROR_HANDLER)
- `/workflows/error-handler/TESTING.md` - Testing guide

**Notes:**
- Google Drive folder IDs for error logs and throttle file need to be configured in the workflow
- Gmail credentials need to be connected to the Send Email node
- Email recipient hardcoded to: `tal.horowitz@yourmovetp.com`
