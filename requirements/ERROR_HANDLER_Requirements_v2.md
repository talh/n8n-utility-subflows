# ERROR_HANDLER Subflow Requirements

**Document Version:** 2.0  
**Date:** January 14, 2026  
**Status:** Draft - Pending Approval  
**Subflow Name:** ERROR_HANDLER  
**Category:** Operational  
**Dependencies:** Gmail/SMTP API, Google Drive API

---

## Table of Contents

1. [Purpose and Motivation](#1-purpose-and-motivation)
2. [Subflow Identity](#2-subflow-identity)
3. [Architecture Overview](#3-architecture-overview)
4. [Error Classification Taxonomy](#4-error-classification-taxonomy)
5. [Operations Specification](#5-operations-specification)
6. [Input/Output Contracts](#6-inputoutput-contracts)
7. [Error Handling](#7-error-handling)
8. [Recovery Strategies](#8-recovery-strategies)
9. [Design by Contract](#9-design-by-contract)
10. [Test Requirements](#10-test-requirements)
11. [Implementation Notes](#11-implementation-notes)
12. [Success Criteria](#12-success-criteria)

---

## 1. Purpose and Motivation

### 1.1 Problem Statement

Production automation pipelines require robust error handling that:
- Classifies errors consistently across all stages and subflows
- Provides intelligent recovery recommendations based on error type
- Notifies appropriate stakeholders without creating alert fatigue
- Maintains detailed audit logs for debugging and analysis
- Operates independently without circular dependencies
- Works even when business systems (trackers, analytics) are unavailable

### 1.2 Traditional Approach Issues

Hardcoded error handling in each workflow suffers from:
- **Inconsistency**: Each developer handles errors differently
- **Duplication**: Same error classification logic repeated everywhere
- **Missing notifications**: Some errors go unnoticed
- **Poor audit trail**: No centralized error logging
- **Circular dependencies**: Error handler depends on systems that can also fail
- **Tight coupling**: Error handling mixed with business logic
- **Difficult maintenance**: Fixing error handling requires changes across multiple workflows

### 1.3 Foundational Solution

The **ERROR_HANDLER** subflow provides a **zero-dependency, foundational** error handling system that:
- Classifies all errors into a standard taxonomy (14 error types)
- Logs errors to dedicated error log files (separate from business systems)
- Sends email notifications for critical/important errors
- Returns structured error data for callers to make business decisions
- **Never touches business data** (Master Tracker, analytics, etc.)
- **Works independently** even when all other systems fail

This foundational approach ensures:
- **Zero circular dependencies** - Can handle errors from any subflow, including operational ones
- **Maximum reliability** - Minimal dependencies mean minimal failure points
- **Clear separation** - Error handling vs. business logic are distinct
- **Easy testing** - Can be tested in complete isolation
- **Universal applicability** - Every subflow uses ERROR_HANDLER

---

## 2. Subflow Identity

| Attribute | Value |
|-----------|-------|
| **Subflow Name** | ERROR_HANDLER |
| **Workflow Name (n8n)** | ERROR_HANDLER |
| **Folder Name** | error-handler |
| **Version** | 2.0.0 |
| **Category** | Operational |
| **Dependencies** | Gmail/SMTP API, Google Drive API |
| **File Location** | `/workflows/error-handler/` |

---

## 3. Architecture Overview

### 3.1 High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│                     PARENT WORKFLOW                          │
│  Operation fails with error                                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   ERROR_HANDLER SUBFLOW                      │
│                                                              │
│  INPUT: error object, context                               │
│                                                              │
│  1. Generate unique error_id (ERR-YYYYMMDD-HHMMSS-UUID)     │
│  2. Classify error into taxonomy (type, subtype, severity)  │
│  3. Determine recovery action based on classification       │
│  4. Send email notification (if requested)                  │
│  5. Write to dedicated error log file                       │
│  6. Prepare tracker_update_data for caller                  │
│  7. Return complete error response                          │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
         ┌────────────────────────────┐
         │  ERROR_HANDLER Response     │
         │  Returns to caller:         │
         │  - error_id                 │
         │  - classification           │
         │  - recovery_action          │
         │  - tracker_update_data      │
         │  - recommended_steps        │
         └─────────────┬───────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                  CALLER'S RESPONSIBILITY                     │
│                                                              │
│  IF (response.tracker_update_data.should_update):           │
│    → Call TRACKER_UPDATE with provided data                 │
│                                                              │
│  IF (needsDetailedAnalytics):                               │
│    → Call ANALYTICS_LOGGER with classification              │
│                                                              │
│  IF (response.recovery_action.action === 'retry'):          │
│    → Wait and retry operation                               │
│  ELSE IF (response.recovery_action.action === 'abort'):     │
│    → Stop execution                                         │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Data Flow

```
ERROR occurs in workflow
        │
        ▼
ERROR_HANDLER (classify + log + notify)
        │
        ▼
Returns: {
  error_id,
  classification,
  recovery_action,
  tracker_update_data  ← Prepared but not executed
}
        │
        ▼
Caller decides what to do
        ├─→ Update tracker? → Call TRACKER_UPDATE
        ├─→ Log analytics? → Call ANALYTICS_LOGGER
        └─→ Retry? → Implement retry logic
```

### 3.3 Key Concepts

**Zero Dependencies**: ERROR_HANDLER has no dependencies on business systems (tracker, analytics, other subflows). It only depends on Gmail/SMTP and Google Drive for its own error logs.

**Separation of Concerns**: ERROR_HANDLER provides **information** (classification, recommendations), the caller makes **decisions** (update tracker, retry, abort).

**Error ID**: Unique identifier for each error (`ERR-20260114-103000-abc123`) that enables tracking and correlation.

**Classification Taxonomy**: 14 standardized error types across 5 categories (API, File, Data, Config, Tracker errors).

**Recovery Actions**: Standardized recommendations (retry, retry with backoff, skip, abort, use_fallback) based on error type and recoverability.

**Tracker Update Data**: Prepared data structure that callers can use to update trackers, but ERROR_HANDLER never executes the update.

---

## 4. Error Classification Taxonomy

### 4.1 Classification Matrix

All errors are classified into one of 14 types across 5 categories:

| Type | Subtype | Severity | Recoverable | Default Action | Description |
|------|---------|----------|-------------|----------------|-------------|
| `API_ERROR` | `RATE_LIMIT` | warning | Yes | retry with backoff (60s) | API rate limit exceeded |
| `API_ERROR` | `AUTH_FAILED` | critical | No | abort, notify | Authentication failed |
| `API_ERROR` | `TIMEOUT` | warning | Yes | retry (immediate) | Request timed out |
| `API_ERROR` | `SERVER_ERROR` | error | Yes | retry with backoff | API server error (500-503) |
| `FILE_ERROR` | `NOT_FOUND` | error | No | abort, notify | File does not exist |
| `FILE_ERROR` | `PERMISSION_DENIED` | error | No | abort, notify | No access to file |
| `FILE_ERROR` | `QUOTA_EXCEEDED` | critical | No | abort, notify | Storage quota exceeded |
| `DATA_ERROR` | `VALIDATION_FAILED` | error | No | skip, notify | Data validation failed |
| `DATA_ERROR` | `PARSE_FAILED` | error | Partial | retry or skip | Could not parse data (JSON, etc.) |
| `CONFIG_ERROR` | `MISSING_CONFIG` | critical | No | abort, notify | Configuration file missing |
| `CONFIG_ERROR` | `INVALID_CONFIG` | error | No | abort, notify | Configuration syntax invalid |
| `TRACKER_ERROR` | `UPDATE_FAILED` | warning | Yes | retry | Tracker update operation failed |
| `TRACKER_ERROR` | `ROW_NOT_FOUND` | error | No | skip, notify | Tracker row does not exist |
| `UNKNOWN` | - | error | No | abort, notify | Unclassified error |

### 4.2 Severity Levels

| Severity | Definition | Typical Response | Notification |
|----------|------------|------------------|--------------|
| **warning** | Temporary issue, likely to resolve | Retry automatically | Optional |
| **error** | Significant issue requiring attention | Notify, attempt recovery | Always |
| **critical** | System-level failure, blocks all work | Immediate notification, abort | Always (high priority) |

### 4.3 Recoverability

**Recoverable errors** (retry possible):
- Rate limits (wait and retry)
- Timeouts (retry with same or modified parameters)
- Server errors (transient issues)
- Tracker update failures (can retry)

**Non-recoverable errors** (retry futile):
- Authentication failures (credentials invalid)
- File not found (file doesn't exist)
- Permission denied (no access rights)
- Config errors (syntax/missing files)

### 4.4 Classification Algorithm

```
1. Check if error.code matches known codes → Classify by code
2. If no code, analyze error.message for patterns
3. If still unclassified → Type: UNKNOWN, Severity: error, Recoverable: false
```

**Pattern Matching Examples**:
- Message contains "429" or "rate limit" → API_ERROR / RATE_LIMIT
- Message contains "not found" → FILE_ERROR / NOT_FOUND
- Message contains "permission denied" → FILE_ERROR / PERMISSION_DENIED
- Message contains "timeout" → API_ERROR / TIMEOUT

---

## 5. Operations Specification

The ERROR_HANDLER provides three operations:

| Operation | Purpose |
|-----------|---------|
| `handle` | Complete error handling (classify, log, notify, return data) |
| `classify` | Classification only (no side effects) |
| `recover` | Attempt specific recovery action |

---

## 6. Input/Output Contracts

### 6.1 Operation: `handle`

**Purpose**: Main entry point for error handling. Classifies error, logs to dedicated file, sends notification (optional), and returns structured data for caller to act upon.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `error` | Object | Yes | - | Error object from n8n |
| `error.message` | String | Yes | - | Error message text |
| `error.code` | String | No | - | Error code if available |
| `error.stack` | String | No | - | Stack trace if available |
| `context` | Object | Yes | - | Execution context |
| `context.workflow_name` | String | Yes | - | Name of parent workflow |
| `context.stage` | String | Yes | - | Pipeline stage identifier |
| `context.topic_id` | String | No | - | Topic/entry being processed |
| `context.series` | String | No | - | Content series (SFA/TL/CVC) |
| `context.node_name` | String | No | - | n8n node that failed |
| `context.input_data` | Object | No | - | Input that caused error |
| `recovery_preference` | String | No | `auto` | Override recovery: `auto`, `retry`, `skip`, `abort` |
| `notify` | Boolean | No | `true` | Send email notification |

**Output Format:**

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
      "action": "retry",
      "wait_seconds": 60,
      "max_attempts": 3,
      "fallback_action": "notify_and_skip"
    },
    "notifications_sent": ["email"],
    "log_file": "/Analytics/Debug-Logs/error_logs/2026-01-14_errors.jsonl",
    "recommended_steps": [
      "Wait 60 seconds before retry",
      "If persistent after 3 attempts, check API status at status.anthropic.com",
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
    "execution_id": "exec_abc123",
    "timestamp": "2026-01-14T10:30:00Z",
    "duration_ms": 450
  }
}
```

**Behavior:**
1. Generate unique `error_id` with format `ERR-YYYYMMDD-HHMMSS-{6-char-uuid}`
2. Classify error into taxonomy (type, subtype, severity, recoverable)
3. Determine recovery action based on classification and `recovery_preference`
4. If `notify=true`, send email via Gmail/SMTP node
5. Write error details to dedicated log file: `/Analytics/Debug-Logs/error_logs/{YYYY-MM-DD}_errors.jsonl`
6. Prepare `tracker_update_data` with suggested fields (caller decides whether to use)
7. Generate `recommended_steps` based on error type
8. Return complete response

**Example Usage:**

```javascript
try {
  const result = await callClaudeAPI(prompt);
} catch (error) {
  const eh = await callSubflow('ERROR_HANDLER', {
    error: {
      message: error.message,
      code: error.code,
      stack: error.stack
    },
    context: {
      workflow_name: "Stage-2-Outline-Generation",
      stage: "outline_generation",
      topic_id: "TL_20260114_001",
      series: "TL",
      node_name: "Claude API Call"
    },
    notify: true
  });
  
  // Caller decides what to do with the response
  if (eh.data.tracker_update_data.should_update) {
    await callSubflow('TRACKER_UPDATE', {
      sheet_name: "Troubled-Leaders-Tracker",
      entry_id: "TL_20260114_001",
      updates: eh.data.tracker_update_data
    });
  }
  
  if (eh.data.recovery_action.action === 'retry') {
    await sleep(eh.data.recovery_action.wait_seconds * 1000);
    return retry();
  }
}
```

### 6.2 Operation: `classify`

**Purpose**: Classify an error without side effects (no logging, no notification). Useful for analysis or custom handling.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `error` | Object | Yes | - | Error object to classify |
| `context` | Object | Yes | - | Execution context |

**Output Format:**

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
    "suggested_recovery": "abort",
    "related_errors": [
      {
        "error_id": "ERR-20260114-093000-xyz789",
        "timestamp": "2026-01-14T09:30:00Z",
        "similarity": "Same error type, same node"
      }
    ]
  },
  "metadata": {
    "execution_id": "exec_def456",
    "timestamp": "2026-01-14T10:35:00Z",
    "duration_ms": 89
  }
}
```

**Behavior:**
1. Classify error into taxonomy
2. Suggest recovery action
3. Search recent error logs for similar errors (last 24 hours)
4. Return classification without creating log entry or sending notification

**Example Usage:**

```javascript
// Classify first to decide if notification is needed
const classification = await callSubflow('ERROR_HANDLER', {
  operation: 'classify',
  error: error,
  context: context
});

if (classification.data.classification.severity === 'critical') {
  // Now do full handling with notification
  await callSubflow('ERROR_HANDLER', {
    operation: 'handle',
    error: error,
    context: context,
    notify: true
  });
}
```

### 6.3 Operation: `recover`

**Purpose**: Attempt a specific recovery action for a previously handled error.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `error_id` | String | Yes | - | Error ID from previous `handle` call |
| `recovery_action` | String | Yes | - | Action to attempt: `retry`, `skip`, `abort`, `use_fallback` |
| `retry_context` | Object | No | - | Modified parameters for retry |

**Output Format:**

```json
{
  "success": true,
  "data": {
    "error_id": "ERR-20260114-103000-abc123",
    "recovery_action": "retry",
    "recovery_successful": true,
    "retry_result": {
      "status": "completed",
      "message": "Retry succeeded on attempt 2",
      "data": { /* result data */ }
    }
  },
  "metadata": {
    "execution_id": "exec_ghi789",
    "timestamp": "2026-01-14T10:40:00Z",
    "duration_ms": 234
  }
}
```

**Behavior:**
1. Retrieve error details from `error_id` (from error log file)
2. Validate `recovery_action` is appropriate for error type
3. Execute recovery action:
   - **retry**: Re-execute failed operation with optional `retry_context`
   - **skip**: Mark error as skipped, allow workflow to continue
   - **abort**: Stop workflow execution, return failure
   - **use_fallback**: Switch to alternative method/data source
4. Log recovery attempt and result
5. Return recovery outcome

**Example Usage:**

```javascript
// Initial error handling
const eh = await ERROR_HANDLER({error, context});
const errorId = eh.data.error_id;

// Later, attempt manual recovery
const recovery = await callSubflow('ERROR_HANDLER', {
  operation: 'recover',
  error_id: errorId,
  recovery_action: 'retry',
  retry_context: {
    use_fallback_model: true,
    reduce_token_count: true
  }
});

if (recovery.data.recovery_successful) {
  console.log('Recovery succeeded');
} else {
  console.log('Recovery failed, aborting');
}
```

---

## 7. Error Handling

### 7.1 ERROR_HANDLER's Own Error Codes

Even ERROR_HANDLER can fail. These errors are handled internally:

| Error Code | Trigger Condition | Recovery Action |
|------------|-------------------|-----------------|
| `CLASSIFICATION_FAILED` | Could not classify the error | Use 'UNKNOWN' type, log warning |
| `NOTIFICATION_FAILED` | Could not send email notification | Log failure to error log, continue |
| `LOG_WRITE_FAILED` | Could not write to error log file | Log to console, continue |
| `INVALID_RECOVERY_ACTION` | Unknown recovery action requested | Return error, suggest valid actions |

### 7.2 Error Response Format

When ERROR_HANDLER itself fails:

```json
{
  "success": false,
  "error": {
    "code": "NOTIFICATION_FAILED",
    "message": "Could not send error notification email",
    "details": {
      "original_error_id": "ERR-20260114-103000-abc123",
      "notification_error": "SMTP connection failed",
      "smtp_host": "smtp.gmail.com",
      "attempted_at": "2026-01-14T10:30:05Z"
    }
  },
  "metadata": {
    "execution_id": "exec_error_xyz",
    "timestamp": "2026-01-14T10:30:05Z",
    "duration_ms": 234
  }
}
```

### 7.3 Graceful Degradation

ERROR_HANDLER is designed to succeed even when its dependencies fail:

**Priority Levels:**
1. **Always succeeds**: Error classification, error_id generation, recovery determination
2. **High priority**: Write to error log file
3. **Lower priority**: Send email notification

**Failure Scenarios:**

| What Fails | ERROR_HANDLER Behavior |
|------------|------------------------|
| Email send fails | Log failure, continue, return `notifications_sent: []` |
| File write fails | Log to console, continue, still return classification |
| Both fail | Classification and error_id still generated and returned |

**Minimum Guarantee:**
Even if both email and file logging fail, ERROR_HANDLER always returns:
- `error_id`
- `classification`
- `recovery_action`
- `tracker_update_data`
- `recommended_steps`

This ensures error handling never completely fails.

### 7.4 Error Log File Format

**Location:** `/Analytics/Debug-Logs/error_logs/{YYYY-MM-DD}_errors.jsonl`

**Format:** JSON Lines (one JSON object per line)

**Daily Rotation:** New file created each day (YYYY-MM-DD)

**Log Entry Structure:**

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
    "stack": "Error: Rate limit exceeded\n  at anthropicAPI.call (/app/api.js:145)\n  at ..."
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
    "action": "retry",
    "wait_seconds": 60,
    "max_attempts": 3,
    "fallback_action": "notify_and_skip"
  },
  "notification_sent": true,
  "notification_email": "tal.horowitz@yourmovetp.com"
}
```

---

## 8. Recovery Strategies

### 8.1 Recovery Action Types

| Action | Description | When Used | Implementation |
|--------|-------------|-----------|----------------|
| `retry` | Re-execute immediately | Transient errors (timeouts) | Caller implements retry loop |
| `retry_with_backoff` | Re-execute after delay | Rate limits, server errors | Wait specified seconds, then retry |
| `skip` | Continue without this item | Non-critical data errors | Mark as skipped, continue workflow |
| `abort` | Stop execution | Critical errors, auth failures | Throw error, stop workflow |
| `notify_and_skip` | Alert then continue | Partial failures | Send notification, skip item |
| `notify_and_abort` | Alert then stop | Critical failures | Send notification, throw error |
| `use_fallback` | Switch to alternative | Service unavailable | Use backup method/data source |

### 8.2 Recovery Decision Matrix

| Classification | Severity | Recoverable | Default Recovery Action | Rationale |
|----------------|----------|-------------|-------------------------|-----------|
| API_ERROR/RATE_LIMIT | warning | Yes | retry_with_backoff (60s) | Rate limits clear after time |
| API_ERROR/TIMEOUT | warning | Yes | retry (immediate) | Timeouts often transient |
| API_ERROR/AUTH_FAILED | critical | No | abort, notify | Credentials invalid, cannot proceed |
| API_ERROR/SERVER_ERROR | error | Yes | retry_with_backoff (5s) | Server issues often temporary |
| FILE_ERROR/NOT_FOUND | error | No | abort, notify | File doesn't exist, cannot proceed |
| FILE_ERROR/PERMISSION_DENIED | error | No | abort, notify | No access, cannot proceed |
| FILE_ERROR/QUOTA_EXCEEDED | critical | No | abort, notify | Storage full, system-level issue |
| DATA_ERROR/VALIDATION_FAILED | error | No | skip, notify | Bad data, skip this item |
| DATA_ERROR/PARSE_FAILED | error | Partial | retry or skip | May work with modified input |
| CONFIG_ERROR/MISSING_CONFIG | critical | No | abort, notify | Configuration required |
| CONFIG_ERROR/INVALID_CONFIG | error | No | abort, notify | Fix configuration, cannot continue |
| TRACKER_ERROR/UPDATE_FAILED | warning | Yes | retry | Tracker issues often transient |
| TRACKER_ERROR/ROW_NOT_FOUND | error | No | skip, notify | Row doesn't exist, skip this item |
| UNKNOWN | error | No | abort, notify | Unknown errors are risky |

### 8.3 Retry Configuration

**Default Retry Parameters:**

```json
{
  "max_attempts": 3,
  "backoff_multiplier": 2,
  "initial_wait_seconds": 2,
  "max_wait_seconds": 300
}
```

**Exponential Backoff Schedule:**
- Attempt 1: Immediate (0 seconds)
- Attempt 2: Wait 2 seconds
- Attempt 3: Wait 4 seconds
- Attempt 4: Wait 8 seconds
- Attempt 5+: Wait 16, 32, 64... (capped at max_wait_seconds)

**Retry with Backoff Example:**

```javascript
async function retryWithBackoff(operation, errorHandler) {
  let attempt = 0;
  const maxAttempts = 3;
  const backoffMultiplier = 2;
  let waitSeconds = 2;
  
  while (attempt < maxAttempts) {
    try {
      return await operation();
    } catch (error) {
      attempt++;
      
      const eh = await errorHandler.handle(error);
      
      if (eh.recovery_action.action !== 'retry') {
        throw error;
      }
      
      if (attempt >= maxAttempts) {
        throw new Error(`Max attempts (${maxAttempts}) exceeded`);
      }
      
      console.log(`Retry attempt ${attempt} after ${waitSeconds}s`);
      await sleep(waitSeconds * 1000);
      waitSeconds *= backoffMultiplier;
    }
  }
}
```

### 8.4 Fallback Strategies

When primary operation fails, fallback options:

| Primary Operation | Fallback Option | When to Use |
|-------------------|-----------------|-------------|
| Claude Opus 4 API | Claude Sonnet 4.5 API | Model unavailable or rate limited |
| Primary API endpoint | Backup API endpoint | Server errors, timeouts |
| Master Tracker | Local cache | Tracker unavailable |
| Real-time web search | Cached search results | Search API rate limited |
| Premium data source | Free data source | Quota exceeded |

**Fallback Implementation Example:**

```javascript
try {
  result = await callPrimaryService();
} catch (error) {
  const eh = await ERROR_HANDLER.handle(error);
  
  if (eh.recovery_action.action === 'use_fallback') {
    console.log('Primary service failed, using fallback');
    result = await callFallbackService();
  } else {
    throw error;
  }
}
```

---

## 9. Design by Contract

### 9.1 Preconditions

**For all operations:**
- `error` object must be provided
- `error.message` must be a non-empty string
- `context` object must be provided
- `context.workflow_name` must be a non-empty string
- `context.stage` must be a non-empty string

**For `handle` operation:**
- `notify` must be boolean if provided
- `recovery_preference` must be one of: `auto`, `retry`, `skip`, `abort`

**For `recover` operation:**
- `error_id` must match format `ERR-YYYYMMDD-HHMMSS-{6chars}`
- `error_id` must exist in error log files (from previous handle call)
- `recovery_action` must be one of: `retry`, `skip`, `abort`, `use_fallback`

### 9.2 Postconditions

**For successful `handle` operation:**
- `success` = true
- `error_id` is generated and unique
- `classification` contains all required fields (type, subtype, severity, recoverable)
- `recovery_action` contains all required fields (action, wait_seconds if retry)
- `tracker_update_data` is populated if `context.topic_id` provided
- `recommended_steps` array is non-empty
- Error is logged to file (unless file write fails)
- Email sent if `notify=true` (unless email fails)

**For successful `classify` operation:**
- `success` = true
- `classification` is complete
- `suggested_recovery` is provided
- No side effects (no logs, no emails)

**For successful `recover` operation:**
- `success` = true
- `recovery_successful` indicates outcome
- Recovery attempt is logged

### 9.3 Invariants

**Throughout execution:**
- ERROR_HANDLER never modifies Master Tracker directly
- ERROR_HANDLER never calls other subflows (except Gmail/Drive APIs)
- Error log files are append-only (never modified or deleted)
- Error IDs are globally unique
- Classification taxonomy remains consistent
- All timestamps are ISO 8601 format (UTC)

### 9.4 Interface Contract

**Standard Response Envelope:**

All operations return responses wrapped in this structure:

```typescript
interface SubflowResponse<T> {
  success: boolean;
  data?: T;
  error?: {
    code: string;
    message: string;
    details?: object;
  };
  metadata: {
    execution_id: string;
    timestamp: string;  // ISO 8601 UTC
    duration_ms: number;
  };
}
```

**Type Definitions:**

```typescript
// Error classification
interface ErrorClassification {
  type: ErrorType;
  subtype: string;
  severity: 'warning' | 'error' | 'critical';
  recoverable: boolean;
}

// Recovery action
interface RecoveryAction {
  action: 'retry' | 'retry_with_backoff' | 'skip' | 'abort' | 'notify_and_skip' | 'notify_and_abort' | 'use_fallback';
  wait_seconds?: number;
  max_attempts?: number;
  fallback_action?: string;
}

// Tracker update data (prepared for caller)
interface TrackerUpdateData {
  suggested_status: string;
  error_message: string;
  error_id: string;
  should_update: boolean;
  timestamp: string;
}

// Error context
interface ErrorContext {
  workflow_name: string;
  stage: string;
  topic_id?: string;
  series?: string;
  node_name?: string;
  input_data?: object;
}
```

---

## 10. Test Requirements

### 10.1 Unit Tests

| Test ID | Test Name | Input | Expected Output | Pass Criteria |
|---------|-----------|-------|-----------------|---------------|
| EH-U01 | Classify rate limit error | 429 error code | `type: "API_ERROR", subtype: "RATE_LIMIT"` | Correct classification |
| EH-U02 | Classify file not found | File error message | `type: "FILE_ERROR", subtype: "NOT_FOUND"` | Correct classification |
| EH-U03 | Classify auth error | 401 error code | `severity: "critical"` | Critical severity |
| EH-U04 | Classify unknown error | Unrecognized error | `type: "UNKNOWN"` | Fallback classification |
| EH-U05 | Generate error ID | Any error | Format: `ERR-YYYYMMDD-HHMMSS-{6}` | Correct format |
| EH-U06 | Error ID uniqueness | Generate 1000 IDs | All unique | No collisions |
| EH-U07 | Recovery for recoverable | Rate limit error | `recovery_action: "retry"` | Correct recovery |
| EH-U08 | Recovery for non-recoverable | Auth error | `recovery_action: "abort"` | Correct recovery |
| EH-U09 | Tracker update data prep | Error with topic_id | `tracker_update_data` populated | All fields present |
| EH-U10 | Tracker update skip | Error without topic_id | `should_update: false` | Skips update |
| EH-U11 | Context preservation | Full context provided | All fields in log | No data loss |
| EH-U12 | Recommended steps | Any classified error | Non-empty steps array | Helpful steps |
| EH-U13 | Notification flag | `notify: false` | `notifications_sent: []` | Respects flag |
| EH-U14 | Recovery preference override | `recovery_preference: "skip"` | Overrides default recovery | Preference respected |

### 10.2 Error Handling Tests

| Test ID | Test Name | Input | Expected Output | Pass Criteria |
|---------|-----------|-------|-----------------|---------------|
| EH-E01 | Email send failure | Invalid SMTP config | `NOTIFICATION_FAILED` logged | Continues gracefully |
| EH-E02 | File write failure | Drive permission error | `LOG_WRITE_FAILED` | Continues gracefully |
| EH-E03 | Complete failure | Email AND file fail | Still returns classification | Minimum guarantee met |
| EH-E04 | Invalid recovery action | Unknown action | `INVALID_RECOVERY_ACTION` | Error returned |
| EH-E05 | Missing required field | No error.message | Validation error | Precondition enforced |
| EH-E06 | Invalid error_id format | Bad format in recover | `INVALID_ERROR_ID` | Format validated |
| EH-E07 | Error_id not found | Non-existent ID | `ERROR_NOT_FOUND` | Existence checked |

### 10.3 Error Type Coverage Tests

Test each of the 14 error types:

| Test ID | Error Type | Subtype | Test Scenario | Pass Criteria |
|---------|------------|---------|---------------|---------------|
| EH-ET01 | API_ERROR | RATE_LIMIT | Simulate 429 response | Classified correctly |
| EH-ET02 | API_ERROR | AUTH_FAILED | Invalid API key | Classified as critical |
| EH-ET03 | API_ERROR | TIMEOUT | Request timeout | Classified as warning |
| EH-ET04 | API_ERROR | SERVER_ERROR | 500 response | Classified correctly |
| EH-ET05 | FILE_ERROR | NOT_FOUND | Missing file | Classified correctly |
| EH-ET06 | FILE_ERROR | PERMISSION_DENIED | No file access | Classified correctly |
| EH-ET07 | FILE_ERROR | QUOTA_EXCEEDED | Storage full | Classified as critical |
| EH-ET08 | DATA_ERROR | VALIDATION_FAILED | Invalid data | Classified correctly |
| EH-ET09 | DATA_ERROR | PARSE_FAILED | JSON parse error | Classified correctly |
| EH-ET10 | CONFIG_ERROR | MISSING_CONFIG | Config file missing | Classified as critical |
| EH-ET11 | CONFIG_ERROR | INVALID_CONFIG | Malformed config | Classified correctly |
| EH-ET12 | TRACKER_ERROR | UPDATE_FAILED | Tracker write fail | Classified as warning |
| EH-ET13 | TRACKER_ERROR | ROW_NOT_FOUND | Missing tracker row | Classified correctly |
| EH-ET14 | UNKNOWN | - | Unrecognized error | Falls back to UNKNOWN |

### 10.4 Integration Tests

| Test ID | Test Name | Description | Pass Criteria |
|---------|-----------|-------------|---------------|
| EH-I01 | Full error handling flow | Error → handle → log → notify | All steps complete |
| EH-I02 | Email notification | Real SMTP send | Email received |
| EH-I03 | Error log file writing | Write to Drive | File created/appended |
| EH-I04 | Daily log rotation | Errors across midnight | New file created |
| EH-I05 | Caller uses tracker data | ERROR_HANDLER → TRACKER_UPDATE | Tracker updated correctly |
| EH-I06 | Concurrent error handling | Multiple simultaneous errors | No interference |
| EH-I07 | Classify operation | Classification without side effects | No logs/emails created |
| EH-I08 | Recover operation | Retry after initial error | Recovery attempted |
| EH-I09 | Independence test | Master Tracker unavailable | ERROR_HANDLER works normally |
| EH-I10 | Independence test | TRACKER_UPDATE fails | ERROR_HANDLER handles its error |
| EH-I11 | No circular dependency | ERROR_HANDLER → caller → TRACKER_UPDATE → ERROR_HANDLER | No infinite loops |
| EH-I12 | Pattern integration | Full stage workflow with errors | All errors handled consistently |

### 10.5 Performance Tests

| Test ID | Test Name | Target | Measurement |
|---------|-----------|--------|-------------|
| EH-P01 | Classification speed | < 50ms | Time to classify error |
| EH-P02 | Full handling speed | < 500ms | Complete handle operation |
| EH-P03 | Concurrent throughput | 100 errors/second | Concurrent error handling |
| EH-P04 | Log file write speed | < 100ms | Append to error log |
| EH-P05 | Email send speed | < 2000ms | SMTP send operation |

---

## 11. Implementation Notes

### 11.1 N8N Workflow Structure

**Required Nodes:**

```
1. Webhook Trigger
   └─> Accepts JSON input with error and context

2. Code Node: Validate Input
   └─> Check required fields, enforce preconditions

3. Code Node: Generate Error ID
   └─> Format: ERR-{YYYYMMDD}-{HHMMSS}-{6-char-uuid}

4. Code Node: Classify Error
   └─> Match against taxonomy, determine type/subtype/severity

5. Code Node: Determine Recovery Action
   └─> Based on classification and recovery_preference

6. IF Node: Check notify flag
   ├─> TRUE: Gmail/SMTP Node
   └─> FALSE: Skip

7. Google Drive Node: Append to Error Log
   └─> File: /Analytics/Debug-Logs/error_logs/{YYYY-MM-DD}_errors.jsonl

8. Code Node: Prepare Tracker Update Data
   └─> Generate suggested fields for caller

9. Code Node: Generate Recommended Steps
   └─> Error-type-specific recommendations

10. Code Node: Format Response
    └─> Wrap in standard response envelope

11. Response Node: Return to Caller
```

### 11.2 Error Classification Implementation

```javascript
function classifyError(error, context) {
  // Priority 1: Check error.code
  if (error.code) {
    const classification = classifyByCode(error.code);
    if (classification) return classification;
  }
  
  // Priority 2: Pattern match error.message
  const message = error.message.toLowerCase();
  
  // API Errors
  if (message.includes('429') || message.includes('rate limit')) {
    return {
      type: 'API_ERROR',
      subtype: 'RATE_LIMIT',
      severity: 'warning',
      recoverable: true
    };
  }
  
  if (message.includes('401') || message.includes('authentication') || message.includes('unauthorized')) {
    return {
      type: 'API_ERROR',
      subtype: 'AUTH_FAILED',
      severity: 'critical',
      recoverable: false
    };
  }
  
  if (message.includes('timeout') || message.includes('timed out')) {
    return {
      type: 'API_ERROR',
      subtype: 'TIMEOUT',
      severity: 'warning',
      recoverable: true
    };
  }
  
  if (message.includes('500') || message.includes('502') || message.includes('503') || message.includes('server error')) {
    return {
      type: 'API_ERROR',
      subtype: 'SERVER_ERROR',
      severity: 'error',
      recoverable: true
    };
  }
  
  // File Errors
  if (message.includes('not found') || message.includes('does not exist')) {
    return {
      type: 'FILE_ERROR',
      subtype: 'NOT_FOUND',
      severity: 'error',
      recoverable: false
    };
  }
  
  if (message.includes('permission denied') || message.includes('access denied') || message.includes('forbidden')) {
    return {
      type: 'FILE_ERROR',
      subtype: 'PERMISSION_DENIED',
      severity: 'error',
      recoverable: false
    };
  }
  
  if (message.includes('quota exceeded') || message.includes('storage full')) {
    return {
      type: 'FILE_ERROR',
      subtype: 'QUOTA_EXCEEDED',
      severity: 'critical',
      recoverable: false
    };
  }
  
  // Data Errors
  if (message.includes('validation failed') || message.includes('invalid data')) {
    return {
      type: 'DATA_ERROR',
      subtype: 'VALIDATION_FAILED',
      severity: 'error',
      recoverable: false
    };
  }
  
  if (message.includes('parse') || message.includes('json') || message.includes('syntax error')) {
    return {
      type: 'DATA_ERROR',
      subtype: 'PARSE_FAILED',
      severity: 'error',
      recoverable: true  // Partial recoverability
    };
  }
  
  // Config Errors
  if (message.includes('config') && (message.includes('not found') || message.includes('missing'))) {
    return {
      type: 'CONFIG_ERROR',
      subtype: 'MISSING_CONFIG',
      severity: 'critical',
      recoverable: false
    };
  }
  
  if (message.includes('config') && (message.includes('invalid') || message.includes('malformed'))) {
    return {
      type: 'CONFIG_ERROR',
      subtype: 'INVALID_CONFIG',
      severity: 'error',
      recoverable: false
    };
  }
  
  // Tracker Errors
  if (message.includes('tracker') && message.includes('update failed')) {
    return {
      type: 'TRACKER_ERROR',
      subtype: 'UPDATE_FAILED',
      severity: 'warning',
      recoverable: true
    };
  }
  
  if (message.includes('tracker') && message.includes('not found')) {
    return {
      type: 'TRACKER_ERROR',
      subtype: 'ROW_NOT_FOUND',
      severity: 'error',
      recoverable: false
    };
  }
  
  // Default: Unknown
  return {
    type: 'UNKNOWN',
    subtype: null,
    severity: 'error',
    recoverable: false
  };
}
```

### 11.3 Error ID Generation

```javascript
function generateErrorId() {
  const now = new Date();
  
  // Date part: YYYYMMDD
  const date = now.toISOString().split('T')[0].replace(/-/g, '');
  
  // Time part: HHMMSS
  const time = now.toISOString().split('T')[1].substring(0, 8).replace(/:/g, '');
  
  // UUID part: First 6 characters of UUID
  const uuid = generateUUID().substring(0, 6);
  
  return `ERR-${date}-${time}-${uuid}`;
}

// Example output: ERR-20260114-103000-a1b2c3
```

### 11.4 Recovery Action Determination

```javascript
function determineRecoveryAction(classification, preference) {
  // If user has preference, respect it (unless dangerous)
  if (preference && preference !== 'auto') {
    return {
      action: preference,
      reason: 'User override'
    };
  }
  
  // Otherwise, use classification-based rules
  const { type, subtype, severity, recoverable } = classification;
  
  // Rate limits: retry with backoff
  if (type === 'API_ERROR' && subtype === 'RATE_LIMIT') {
    return {
      action: 'retry_with_backoff',
      wait_seconds: 60,
      max_attempts: 3,
      fallback_action: 'notify_and_skip',
      reason: 'Rate limit typically clears after 60 seconds'
    };
  }
  
  // Timeouts: retry immediately
  if (type === 'API_ERROR' && subtype === 'TIMEOUT') {
    return {
      action: 'retry',
      wait_seconds: 0,
      max_attempts: 2,
      fallback_action: 'notify_and_abort',
      reason: 'Timeouts often transient, retry immediately'
    };
  }
  
  // Server errors: retry with short backoff
  if (type === 'API_ERROR' && subtype === 'SERVER_ERROR') {
    return {
      action: 'retry_with_backoff',
      wait_seconds: 5,
      max_attempts: 3,
      fallback_action: 'notify_and_abort',
      reason: 'Server errors often temporary'
    };
  }
  
  // Auth failures: abort immediately
  if (type === 'API_ERROR' && subtype === 'AUTH_FAILED') {
    return {
      action: 'abort',
      reason: 'Authentication failure requires credential fix'
    };
  }
  
  // File not found: abort
  if (type === 'FILE_ERROR' && subtype === 'NOT_FOUND') {
    return {
      action: 'abort',
      reason: 'File does not exist, cannot proceed'
    };
  }
  
  // Permission denied: abort
  if (type === 'FILE_ERROR' && subtype === 'PERMISSION_DENIED') {
    return {
      action: 'abort',
      reason: 'No access permission, cannot proceed'
    };
  }
  
  // Quota exceeded: abort with notification
  if (type === 'FILE_ERROR' && subtype === 'QUOTA_EXCEEDED') {
    return {
      action: 'notify_and_abort',
      reason: 'Storage quota exceeded, system-level issue'
    };
  }
  
  // Data validation: skip item
  if (type === 'DATA_ERROR' && subtype === 'VALIDATION_FAILED') {
    return {
      action: 'skip',
      reason: 'Data invalid, skip this item and continue'
    };
  }
  
  // Parse errors: can try with modified input
  if (type === 'DATA_ERROR' && subtype === 'PARSE_FAILED') {
    return {
      action: 'retry',
      wait_seconds: 0,
      max_attempts: 1,
      fallback_action: 'skip',
      reason: 'Parse errors might succeed with cleaned input'
    };
  }
  
  // Config errors: abort
  if (type === 'CONFIG_ERROR') {
    return {
      action: 'abort',
      reason: 'Configuration error requires manual fix'
    };
  }
  
  // Tracker update failed: retry
  if (type === 'TRACKER_ERROR' && subtype === 'UPDATE_FAILED') {
    return {
      action: 'retry',
      wait_seconds: 2,
      max_attempts: 3,
      fallback_action: 'skip',
      reason: 'Tracker updates often succeed on retry'
    };
  }
  
  // Tracker row not found: skip
  if (type === 'TRACKER_ERROR' && subtype === 'ROW_NOT_FOUND') {
    return {
      action: 'skip',
      reason: 'Row does not exist, skip this item'
    };
  }
  
  // Unknown errors: abort with notification
  if (type === 'UNKNOWN') {
    return {
      action: 'notify_and_abort',
      reason: 'Unknown error type, safest to abort'
    };
  }
  
  // Default fallback
  return {
    action: recoverable ? 'retry' : 'abort',
    reason: 'Default action based on recoverability'
  };
}
```

### 11.5 Tracker Update Data Preparation

```javascript
function prepareTrackerUpdateData(error, errorId, context) {
  // Only prepare if topic_id is provided
  if (!context.topic_id) {
    return {
      should_update: false,
      reason: 'No topic_id provided in context'
    };
  }
  
  // Truncate error message to fit tracker field (max 500 chars)
  const errorMessage = error.message.length > 500 
    ? error.message.substring(0, 497) + '...'
    : error.message;
  
  return {
    suggested_status: 'Error',
    error_message: errorMessage,
    error_id: errorId,
    should_update: true,
    timestamp: new Date().toISOString(),
    
    // Additional suggested fields
    last_error_type: classification.type,
    last_error_subtype: classification.subtype,
    error_count: 1  // Caller should increment if multiple errors
  };
}
```

### 11.6 Email Template

```javascript
function formatErrorEmail(errorData) {
  const { error_id, classification, context, recovery_action, recommended_steps, log_file } = errorData;
  
  const subject = `[Content Pipeline] ERROR: ${classification.type} - ${context.stage}`;
  
  const body = `
ERROR NOTIFICATION
═════════════════

Error ID: ${error_id}
Type: ${classification.type} - ${classification.subtype}
Severity: ${classification.severity}
Recoverable: ${classification.recoverable}

CONTEXT
─────────
Workflow: ${context.workflow_name}
Stage: ${context.stage}
Topic ID: ${context.topic_id || 'N/A'}
Series: ${context.series || 'N/A'}
Node: ${context.node_name || 'Unknown'}

ERROR DETAILS
─────────────
${errorData.error.message}

${errorData.error.stack ? `Stack Trace:\n${errorData.error.stack.split('\n').slice(0, 5).join('\n')}` : ''}

RECOVERY ACTION
───────────────
Action: ${recovery_action.action}
${recovery_action.wait_seconds ? `Wait Time: ${recovery_action.wait_seconds} seconds` : ''}
${recovery_action.max_attempts ? `Max Attempts: ${recovery_action.max_attempts}` : ''}
${recovery_action.fallback_action ? `Fallback: ${recovery_action.fallback_action}` : ''}

RECOMMENDED STEPS
─────────────────
${recommended_steps.map((step, i) => `${i + 1}. ${step}`).join('\n')}

ERROR LOG
─────────
${log_file}

Timestamp: ${new Date().toISOString()}
  `.trim();
  
  return { subject, body };
}
```

### 11.7 Recommended Steps Generation

```javascript
function generateRecommendedSteps(classification, context) {
  const steps = [];
  const { type, subtype, recoverable } = classification;
  
  // Type-specific recommendations
  if (type === 'API_ERROR' && subtype === 'RATE_LIMIT') {
    steps.push('Wait 60 seconds before retry');
    steps.push('If persistent after 3 attempts, check API status at status.anthropic.com');
    steps.push('Consider switching to alternative model if rate limits continue');
    steps.push('Review API usage patterns to stay within limits');
  }
  else if (type === 'API_ERROR' && subtype === 'AUTH_FAILED') {
    steps.push('Verify API credentials are correct and not expired');
    steps.push('Check if API key has necessary permissions');
    steps.push('Regenerate API key if needed');
    steps.push('Update credentials in n8n environment variables');
  }
  else if (type === 'API_ERROR' && subtype === 'TIMEOUT') {
    steps.push('Retry immediately (timeouts are often transient)');
    steps.push('If persistent, check network connectivity');
    steps.push('Consider increasing timeout settings if consistently too short');
    steps.push('Check if API service is experiencing issues');
  }
  else if (type === 'API_ERROR' && subtype === 'SERVER_ERROR') {
    steps.push('Wait 5-10 seconds before retry');
    steps.push('Check service status page for known issues');
    steps.push('If persistent, contact API support');
  }
  else if (type === 'FILE_ERROR' && subtype === 'NOT_FOUND') {
    steps.push('Verify file path and name are correct');
    steps.push('Check if file was moved or deleted');
    steps.push('Confirm file ID is correct if using Drive file IDs');
    steps.push('Check if file is in correct folder');
  }
  else if (type === 'FILE_ERROR' && subtype === 'PERMISSION_DENIED') {
    steps.push('Check file sharing permissions');
    steps.push('Ensure service account has access to the file');
    steps.push('Verify file is not restricted by organization policy');
    steps.push('Try accessing file manually to confirm permissions');
  }
  else if (type === 'FILE_ERROR' && subtype === 'QUOTA_EXCEEDED') {
    steps.push('Free up storage space in Google Drive');
    steps.push('Delete unnecessary files or move to archive');
    steps.push('Upgrade storage plan if consistently hitting limits');
    steps.push('This is a system-level issue affecting all workflows');
  }
  else if (type === 'DATA_ERROR' && subtype === 'VALIDATION_FAILED') {
    steps.push('Review input data for correctness');
    steps.push('Check data against validation schema');
    steps.push('Skip this item and continue with valid data');
    steps.push('Log validation errors for later review');
  }
  else if (type === 'DATA_ERROR' && subtype === 'PARSE_FAILED') {
    steps.push('Check if data format matches expected format (JSON, YAML, etc.)');
    steps.push('Look for syntax errors in data');
    steps.push('Try cleaning/sanitizing input before parsing');
    steps.push('Consider using more lenient parser if available');
  }
  else if (type === 'CONFIG_ERROR' && subtype === 'MISSING_CONFIG') {
    steps.push('Check if configuration file exists at expected location');
    steps.push('Verify file name matches what code expects');
    steps.push('Check configuration registry if using CONFIG_LOADER');
    steps.push('Create missing configuration file with required settings');
  }
  else if (type === 'CONFIG_ERROR' && subtype === 'INVALID_CONFIG') {
    steps.push('Validate configuration file syntax (JSON, YAML)');
    steps.push('Check for missing required fields');
    steps.push('Verify field types match expected types');
    steps.push('Compare against example configuration');
  }
  else if (type === 'TRACKER_ERROR' && subtype === 'UPDATE_FAILED') {
    steps.push('Retry tracker update (often succeeds on second attempt)');
    steps.push('Check if Master Tracker is accessible');
    steps.push('Verify sheet name and column names are correct');
    steps.push('Check for schema changes in tracker');
  }
  else if (type === 'TRACKER_ERROR' && subtype === 'ROW_NOT_FOUND') {
    steps.push('Verify Entry_ID is correct');
    steps.push('Check if row was deleted');
    steps.push('Skip this item and continue processing');
    steps.push('Log missing items for review');
  }
  else if (type === 'UNKNOWN') {
    steps.push('Review error message and stack trace carefully');
    steps.push('Check recent code or configuration changes');
    steps.push('Search error message in documentation or online');
    steps.push('Contact development team if error persists');
  }
  
  // Generic steps for all errors
  steps.push(`View detailed error log: ${context.log_file || 'Error log file path'}`);
  steps.push(`Error ID for reference: ${context.error_id || 'Error ID'}`);
  
  return steps;
}
```

### 11.8 Error Log File Management

```javascript
async function writeToErrorLog(errorData) {
  const today = new Date().toISOString().split('T')[0];  // YYYY-MM-DD
  const logPath = `/Analytics/Debug-Logs/error_logs/${today}_errors.jsonl`;
  
  const logEntry = {
    error_id: errorData.error_id,
    timestamp: errorData.timestamp,
    classification: errorData.classification,
    error: {
      message: errorData.error.message,
      code: errorData.error.code,
      stack: errorData.error.stack
    },
    context: errorData.context,
    recovery_action: errorData.recovery_action,
    notification_sent: errorData.notification_sent,
    notification_email: errorData.notification_email
  };
  
  // Convert to JSON string with newline (JSON Lines format)
  const logLine = JSON.stringify(logEntry) + '\n';
  
  try {
    // Append to file (Google Drive API)
    await googleDrive.appendToFile(logPath, logLine);
    return { success: true, log_file: logPath };
  } catch (error) {
    // Fallback: log to console
    console.error('Failed to write to error log file:', error);
    console.log('ERROR LOG ENTRY:', logLine);
    return { success: false, error: error.message };
  }
}
```

---

## 12. Success Criteria

### 12.1 Functional Requirements ✓

- [ ] All three operations implemented (handle, classify, recover)
- [ ] Error classification taxonomy complete (14 types)
- [ ] Error ID generation working (unique, correct format)
- [ ] Email notifications working via Gmail/SMTP
- [ ] Error log files created and appended to correctly
- [ ] Daily log rotation working (new file each day)
- [ ] Tracker update data preparation working
- [ ] Recovery action determination working for all error types
- [ ] Recommended steps generation working
- [ ] Graceful degradation working (email and file failures handled)

### 12.2 Error Handling Requirements ✓

- [ ] All 4 ERROR_HANDLER error codes implemented
- [ ] Error responses follow standard format
- [ ] Notification failures logged and handled
- [ ] File write failures logged and handled
- [ ] Complete failure scenario still returns classification
- [ ] Invalid inputs validated (preconditions enforced)

### 12.3 Testing Requirements ✓

- [ ] All 14 unit tests pass
- [ ] All 7 error handling tests pass
- [ ] All 14 error type coverage tests pass
- [ ] All 12 integration tests pass
- [ ] All 5 performance tests meet targets

### 12.4 Architecture Requirements ✓

- [ ] Zero dependencies on Master Tracker confirmed
- [ ] Zero dependencies on other subflows confirmed
- [ ] Can handle errors from TRACKER_UPDATE
- [ ] Can handle errors from EMAIL_NOTIFIER
- [ ] Can handle errors from ANALYTICS_LOGGER
- [ ] No circular dependencies confirmed
- [ ] Separation of concerns validated (info vs decisions)

### 12.5 Documentation Requirements ✓

- [ ] README.md created with usage examples
- [ ] Contract specification documented
- [ ] All operations documented with examples
- [ ] Recovery strategies explained with examples
- [ ] Error classification taxonomy documented
- [ ] Caller pattern documented and clear

### 12.6 Deployment Requirements ✓

- [ ] Workflow exported to `/workflows/error-handler/workflow.json`
- [ ] No credentials in exported JSON
- [ ] Version 2.0.0 set in workflow and metadata
- [ ] Error log folder created in Drive
- [ ] Documentation includes setup instructions
- [ ] Gmail/SMTP credentials configured

---

## Appendix A: Error ID Format Specification

### A.1 Format Structure

```
ERR-{YYYYMMDD}-{HHMMSS}-{RANDOM}
```

**Components:**
- **Prefix**: `ERR-` (identifies as error ID)
- **Date**: `YYYYMMDD` (8 digits, e.g., `20260114`)
- **Time**: `HHMMSS` (6 digits, e.g., `103000`)
- **Random**: 6 alphanumeric characters (lowercase, e.g., `a1b2c3`)

**Properties:**
- Sortable chronologically
- Human-readable timestamp
- Globally unique (timestamp + random component)
- Easy to reference in communications
- Consistent length (29 characters)

**Example IDs:**
```
ERR-20260114-103000-abc123
ERR-20260114-103001-def456
ERR-20260114-143522-9x8y7z
```

### A.2 Uniqueness Guarantee

The combination of:
- Timestamp (accurate to 1 second)
- Random component (62^6 = ~56 billion possibilities)

Makes collision probability negligible:
- Assuming 1000 errors per second: 0.000000018% collision chance
- In practice, < 10 errors per second typical

---

## Appendix B: Email Notification Configuration

### B.1 Gmail/SMTP Setup

**For Gmail:**
1. Create app-specific password in Google Account
2. Configure n8n Gmail node with:
   - Email: `your-account@gmail.com`
   - App Password: `{app-specific-password}`

**For Custom SMTP:**
1. Configure SMTP node with:
   - Host: `smtp.example.com`
   - Port: `587` (or `465` for SSL)
   - Username: `{smtp-username}`
   - Password: `{smtp-password}`
   - TLS: Enabled

### B.2 Notification Throttling

**Purpose:** Prevent email spam during cascading failures

**Rules:**
1. Same error type for same topic: Max 1 notification per 15 minutes
2. Overall: Max 20 error notifications per hour
3. Critical errors: Always notify (bypass throttling)

**Implementation:**
- Track recent notifications in memory (or small cache file)
- Check before sending each notification
- Log throttled notifications to error log file

**Throttle Check Pseudo-code:**
```javascript
function shouldSendNotification(error_id, classification, context) {
  // Always send for critical errors
  if (classification.severity === 'critical') {
    return true;
  }
  
  // Check if same error type + topic sent recently
  const cacheKey = `${classification.type}_${context.topic_id}`;
  const lastSent = notificationCache.get(cacheKey);
  
  if (lastSent) {
    const minutesSince = (Date.now() - lastSent) / 60000;
    if (minutesSince < 15) {
      console.log(`Throttled: Same error type sent ${minutesSince.toFixed(1)} minutes ago`);
      return false;
    }
  }
  
  // Check overall rate limit
  const recentNotifications = notificationCache.getCountLastHour();
  if (recentNotifications >= 20) {
    console.log(`Throttled: Hit hourly limit (${recentNotifications}/20)`);
    return false;
  }
  
  // Update cache
  notificationCache.set(cacheKey, Date.now());
  notificationCache.incrementHourlyCount();
  
  return true;
}
```

---

## Appendix C: Caller Integration Patterns

### C.1 Basic Pattern

```javascript
// Stage workflow with error handling
async function processOutline(topicId, series) {
  try {
    const outline = await generateOutline(topicId);
    return { success: true, outline };
    
  } catch (error) {
    // Call ERROR_HANDLER
    const eh = await callSubflow('ERROR_HANDLER', {
      error: error,
      context: {
        workflow_name: "Stage-2-Outline-Generation",
        stage: "outline_generation",
        topic_id: topicId,
        series: series,
        node_name: "Claude API - Generate Outline"
      },
      notify: true
    });
    
    // Caller decides: update tracker?
    if (eh.data.tracker_update_data.should_update) {
      await callSubflow('TRACKER_UPDATE', {
        sheet_name: `${series}-Tracker`,
        entry_id: topicId,
        updates: {
          Status: eh.data.tracker_update_data.suggested_status,
          Error_Message: eh.data.tracker_update_data.error_message,
          Error_ID: eh.data.tracker_update_data.error_id,
          Last_Modified: eh.data.tracker_update_data.timestamp
        }
      });
    }
    
    // Caller decides: retry?
    if (eh.data.recovery_action.action === 'retry') {
      await sleep(eh.data.recovery_action.wait_seconds * 1000);
      return processOutline(topicId, series);  // Recursive retry
    }
    
    // Otherwise abort
    throw error;
  }
}
```

### C.2 Subflow Using ERROR_HANDLER

```javascript
// TRACKER_UPDATE subflow handles its own errors
async function TRACKER_UPDATE(params) {
  try {
    // Attempt tracker update
    const result = await updateGoogleSheet(params);
    return { success: true, result };
    
  } catch (error) {
    // TRACKER_UPDATE uses ERROR_HANDLER for its own errors
    const eh = await callSubflow('ERROR_HANDLER', {
      error: error,
      context: {
        workflow_name: "TRACKER_UPDATE",
        stage: "utility",
        node_name: "Google Sheets Update",
        input_data: params
      },
      notify: true
    });
    
    // TRACKER_UPDATE doesn't try to update tracker (circular!)
    // It just returns error info to its caller
    return {
      success: false,
      error_id: eh.data.error_id,
      classification: eh.data.classification,
      recovery_action: eh.data.recovery_action
    };
  }
}
```

### C.3 Advanced Pattern with Retry Loop

```javascript
async function robustOperation(params, maxAttempts = 3) {
  let attempt = 0;
  let lastError = null;
  
  while (attempt < maxAttempts) {
    try {
      const result = await performOperation(params);
      return { success: true, result };
      
    } catch (error) {
      attempt++;
      lastError = error;
      
      // Handle error
      const eh = await callSubflow('ERROR_HANDLER', {
        error: error,
        context: {
          workflow_name: "Robust-Operation",
          stage: "operation",
          node_name: "Perform Operation"
        },
        notify: attempt >= maxAttempts  // Only notify on final failure
      });
      
      // Check if should retry
      if (eh.data.recovery_action.action !== 'retry' && 
          eh.data.recovery_action.action !== 'retry_with_backoff') {
        break;  // Non-recoverable, stop trying
      }
      
      if (attempt >= maxAttempts) {
        break;  // Max attempts reached
      }
      
      // Wait before retry
      const waitSeconds = eh.data.recovery_action.wait_seconds || 0;
      console.log(`Attempt ${attempt}/${maxAttempts} failed, waiting ${waitSeconds}s`);
      await sleep(waitSeconds * 1000);
    }
  }
  
  // All attempts failed
  return {
    success: false,
    error: lastError,
    attempts: attempt
  };
}
```

---

*End of ERROR_HANDLER Requirements Document v2.0*
