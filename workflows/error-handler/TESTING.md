# ERROR_HANDLER Testing Guide

## Overview

This document describes how to test the ERROR_HANDLER subflow using the provided test workflow.

## Test Workflow

**File:** `test-workflow.json`
**Workflow Name:** `TEST_ERROR_HANDLER`

The test workflow provides a comprehensive test harness that exercises all three operations and validates the 14 error type classifications.

---

## Test Categories

### 1. Unit Tests (14 tests)

Test individual functions: classification, ID generation, recovery determination.

| Test ID | Test Name | Input | Expected Output | Validates |
|---------|-----------|-------|-----------------|-----------|
| EH-U01 | Classify rate limit (429) | `error.code: "429"` | `type: API_ERROR, subtype: RATE_LIMIT` | Code-based classification |
| EH-U02 | Classify file not found | `message: "file not found"` | `type: FILE_ERROR, subtype: NOT_FOUND` | Message pattern matching |
| EH-U03 | Classify auth error | `error.code: "401"` | `severity: critical` | Critical severity detection |
| EH-U04 | Classify unknown error | `message: "xyz123abc"` | `type: UNKNOWN` | Fallback classification |
| EH-U05 | Error ID format | Any error | `ERR-YYYYMMDD-HHMMSS-{6}` | ID format validation |
| EH-U06 | Error ID uniqueness | Generate 100 IDs | All unique | Uniqueness guarantee |
| EH-U07 | Recovery for recoverable | Rate limit error | `action: retry_with_backoff` | Retry recommendation |
| EH-U08 | Recovery for non-recoverable | Auth error | `action: abort` | Abort recommendation |
| EH-U09 | Tracker data with topic_id | `context.topic_id: "TL_001"` | `should_update: true` | Tracker data preparation |
| EH-U10 | Tracker data without topic_id | No topic_id | `should_update: false` | Skip tracker update |
| EH-U11 | Context preservation | Full context object | All fields in response | Data integrity |
| EH-U12 | Recommended steps | Any classified error | Non-empty array | Step generation |
| EH-U13 | Notify flag false | `notify: false` | `notifications_sent: []` | Flag respected |
| EH-U14 | Recovery preference override | `recovery_preference: "skip"` | `action: skip` | Override applied |

### 2. Error Type Coverage Tests (14 tests)

Verify each of the 14 error types is correctly classified.

| Test ID | Error Type | Subtype | Test Input | Pass Criteria |
|---------|------------|---------|------------|---------------|
| EH-ET01 | API_ERROR | RATE_LIMIT | `"429 rate limit exceeded"` | Correct type/subtype |
| EH-ET02 | API_ERROR | AUTH_FAILED | `"401 unauthorized"` | Critical severity |
| EH-ET03 | API_ERROR | TIMEOUT | `"request timed out"` | Warning severity |
| EH-ET04 | API_ERROR | SERVER_ERROR | `"500 internal server error"` | Recoverable: true |
| EH-ET05 | FILE_ERROR | NOT_FOUND | `"file does not exist"` | Recoverable: false |
| EH-ET06 | FILE_ERROR | PERMISSION_DENIED | `"permission denied"` | Recoverable: false |
| EH-ET07 | FILE_ERROR | QUOTA_EXCEEDED | `"storage quota exceeded"` | Critical severity |
| EH-ET08 | DATA_ERROR | VALIDATION_FAILED | `"validation failed"` | Action: skip |
| EH-ET09 | DATA_ERROR | PARSE_FAILED | `"JSON parse error"` | Partial recoverable |
| EH-ET10 | CONFIG_ERROR | MISSING_CONFIG | `"config file not found"` | Critical severity |
| EH-ET11 | CONFIG_ERROR | INVALID_CONFIG | `"invalid config syntax"` | Action: abort |
| EH-ET12 | TRACKER_ERROR | UPDATE_FAILED | `"tracker update failed"` | Warning, retry |
| EH-ET13 | TRACKER_ERROR | ROW_NOT_FOUND | `"tracker row not found"` | Action: skip |
| EH-ET14 | UNKNOWN | - | `"xyzabc123unknown"` | Fallback works |

### 3. Error Handling Tests (7 tests)

Test ERROR_HANDLER's own error handling and graceful degradation.

| Test ID | Test Name | Scenario | Expected Behavior |
|---------|-----------|----------|-------------------|
| EH-E01 | Email send failure | Gmail credentials invalid | Continues, `emailSent: false` |
| EH-E02 | File write failure | Drive folder missing | Continues, `log_file: null` |
| EH-E03 | Complete failure | Both email and file fail | Returns classification |
| EH-E04 | Invalid recovery action | `recovery_action: "invalid"` | Validation error |
| EH-E05 | Missing required field | No `error.message` | `DATA_MISSING_REQUIRED` |
| EH-E06 | Invalid error_id format | `error_id: "BAD-FORMAT"` | `DATA_VALIDATION_FAILED` |
| EH-E07 | Invalid operation | `operation: "unknown"` | `DATA_VALIDATION_FAILED` |

### 4. Operation Tests (3 tests)

Test each operation path works correctly.

| Test ID | Operation | Test Description | Pass Criteria |
|---------|-----------|------------------|---------------|
| EH-O01 | handle | Full error handling flow | All fields populated |
| EH-O02 | classify | Classification only | No side effects |
| EH-O03 | recover | Recovery guidance | Guidance returned |

### 5. Integration Tests (6 tests)

Test end-to-end behavior with real services.

| Test ID | Test Name | Description | Prerequisites |
|---------|-----------|-------------|---------------|
| EH-I01 | Full flow with email | Handle error, send notification | Gmail configured |
| EH-I02 | Full flow with logging | Handle error, write to log | Drive configured |
| EH-I03 | Throttle persistence | Send, wait, verify throttle | Drive configured |
| EH-I04 | Daily log rotation | Errors on different dates | Drive configured |
| EH-I05 | Concurrent handling | Multiple errors simultaneously | All configured |
| EH-I06 | Caller pattern | Use response to update tracker | TRACKER_UPDATE exists |

---

## Running Tests

### Quick Test (No External Services)

Run the `classify` operation tests first - these don't require Gmail or Drive:

```json
{
  "test_mode": "classify_only",
  "run_all_error_types": true
}
```

### Full Test (Requires Configuration)

Before running full tests:

1. **Configure Gmail credentials** in the Send Email node
2. **Configure Google Drive folder ID** for:
   - Error log files
   - Throttle state file
3. **Create the folder structure** in Google Drive:
   ```
   /Analytics/Debug-Logs/error_logs/
   ```

Then run:

```json
{
  "test_mode": "full",
  "run_all_tests": true
}
```

### Individual Test

Run a specific test:

```json
{
  "test_mode": "single",
  "test_id": "EH-ET01"
}
```

---

## Test Workflow Usage

### Manual Trigger Input

The test workflow accepts these parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| test_mode | String | `"full"`, `"classify_only"`, `"single"`, `"error_types"` |
| test_id | String | Specific test ID (for single mode) |
| run_all_error_types | Boolean | Run all 14 error type tests |
| skip_email_tests | Boolean | Skip tests requiring Gmail |
| skip_drive_tests | Boolean | Skip tests requiring Drive |

### Test Output

Each test returns:

```json
{
  "test_id": "EH-ET01",
  "test_name": "Classify rate limit error",
  "passed": true,
  "expected": {
    "type": "API_ERROR",
    "subtype": "RATE_LIMIT"
  },
  "actual": {
    "type": "API_ERROR",
    "subtype": "RATE_LIMIT"
  },
  "duration_ms": 45
}
```

### Summary Output

After all tests:

```json
{
  "total_tests": 14,
  "passed": 14,
  "failed": 0,
  "skipped": 0,
  "duration_ms": 1250,
  "results": [...]
}
```

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Email tests fail | Gmail not configured | Add Gmail OAuth2 credentials |
| Log tests fail | Drive folder missing | Create `/Analytics/Debug-Logs/error_logs/` |
| Throttle tests fail | No throttle file | First run creates it |
| All tests timeout | Workflow not imported | Import ERROR_HANDLER first |

### Verifying Setup

1. **Check ERROR_HANDLER is imported:**
   - Open n8n
   - Search for "ERROR_HANDLER" in workflows
   - Verify it exists and has no errors

2. **Check credentials:**
   - Gmail OAuth2 connected
   - Google Drive OAuth2 connected

3. **Check Drive folder:**
   - Navigate to `/Analytics/Debug-Logs/error_logs/`
   - Verify you have write access

---

## Expected Results

### Successful Test Run

```
=== ERROR_HANDLER Test Results ===

Error Type Classification Tests: 14/14 PASSED
Unit Tests: 14/14 PASSED
Error Handling Tests: 7/7 PASSED
Operation Tests: 3/3 PASSED

Total: 38/38 PASSED

All tests completed successfully!
```

### Partial Test Run (No Services)

```
=== ERROR_HANDLER Test Results ===

Error Type Classification Tests: 14/14 PASSED
Unit Tests: 14/14 PASSED
Error Handling Tests: 5/7 PASSED (2 skipped - no Gmail/Drive)
Operation Tests: 1/3 PASSED (2 skipped - no Gmail/Drive)

Total: 34/38 PASSED (4 skipped)

Core functionality verified. Configure Gmail/Drive for full test coverage.
```

---

## Manual Verification

### Verify Error ID Format

```javascript
// Expected format: ERR-YYYYMMDD-HHMMSS-{6chars}
// Example: ERR-20260114-103000-abc123

const errorIdPattern = /^ERR-\d{8}-\d{6}-[a-z0-9]{6}$/;
const isValid = errorIdPattern.test(response.data.error_id);
```

### Verify Classification

```javascript
// Check all required fields present
const classification = response.data.classification;
assert(classification.type !== undefined);
assert(classification.subtype !== undefined);
assert(classification.severity !== undefined);
assert(classification.recoverable !== undefined);
```

### Verify Recovery Action

```javascript
// Check action is valid
const validActions = [
  'retry', 'retry_with_backoff', 'skip', 'abort',
  'notify_and_skip', 'notify_and_abort', 'use_fallback'
];
assert(validActions.includes(response.data.recovery_action.action));
```

---

## Test Data Reference

### Sample Error Objects

**Rate Limit Error:**
```json
{
  "message": "Rate limit exceeded. Please retry after 60 seconds.",
  "code": "429"
}
```

**Auth Error:**
```json
{
  "message": "Invalid API key provided",
  "code": "401"
}
```

**File Not Found:**
```json
{
  "message": "File not found: /Content/3-Drafts/missing.md"
}
```

**Parse Error:**
```json
{
  "message": "Unexpected token at position 42 in JSON"
}
```

### Sample Context Objects

**Full Context:**
```json
{
  "workflow_name": "Stage-2-Outline-Generation",
  "stage": "outline_generation",
  "topic_id": "TL_20260114_001",
  "series": "TL",
  "node_name": "Claude API Call",
  "input_data": {
    "prompt_length": 4500
  }
}
```

**Minimal Context:**
```json
{
  "workflow_name": "Test-Workflow",
  "stage": "testing"
}
```

---

*End of Testing Guide*
