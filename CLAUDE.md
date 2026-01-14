# n8n Utility Sub-Flows Development

## Project Purpose
Development of reusable n8n utility sub-workflows for the Content Pipeline Automation system. Sub-flows are modular, single-purpose workflow components designed for composition into larger pipelines.

## Technology Stack
- **Orchestration**: n8n (self-hosted)
- **Tracking**: Google Sheets (single source of truth)
- **Content**: Claude API, Google Drive
- **Storage**: Google Drive

## Directory Structure
```
/planning/             # Implementation plans (Claude writes here)
/requirements/         # Requirement docs per subflow (human-authored, read-only)
/rules for claude/     # Instruction files Claude must follow (read-only)
/workflows/            # Workflow code organized by subflow
  /[subflow-name]/     # One folder per subflow (lowercase-with-hyphens)
    workflow.json      # Exported n8n workflow (workflow name in SCREAMING_SNAKE_CASE)
    README.md          # Usage documentation
/CLAUDE.md             # This file
```

## Workflow for Developing a New Subflow

### Step 1: Read Requirements
Before starting any subflow, ALWAYS read the corresponding requirement file:
```
/requirements/[subflow-name]-requirements.md
```
Do not proceed without understanding the full requirements.
Ask clarification questions if there is something in the requirements document that you do not completely understand.

### Step 2: Check Rules
Read ALL files in `/rules for claude/` before implementation. These rules are mandatory and override any conflicting instructions.

### Step 3: Create Implementation Plan
Write a plan to `/planning/[subflow-name]-plan.md` containing:
- Summary of requirements understood
- Design by contract specification (preconditions, postconditions, invariants)
- Proposed node sequence
- Error handling approach with specific error codes
- Input/output schema following standard response structure
- Testing checklist
- Versioning (semantic version number)

Wait for approval before proceeding to implementation.

### Step 4: Implement Workflow
Create a new folder under `/workflows/`:
```
/workflows/[subflow-name]/     # lowercase-with-hyphens
  workflow.json                # Workflow name inside: SCREAMING_SNAKE_CASE
  README.md                    # How to use this subflow
```

### Step 5: Document and Commit
Update README.md with usage examples and integration notes following the documentation requirements below.

## File Access Rules
| Folder | Claude Access | Purpose |
|--------|---------------|---------|
| `/requirements/` | READ ONLY | Understand what to build |
| `/rules for claude/` | READ ONLY | Mandatory instructions |
| `/planning/` | READ + WRITE | Create implementation plans |
| `/workflows/` | READ + WRITE | Create subflow folders and code |

## n8n Workflow Commands
- Export workflow: n8n UI → ⋯ → Export → JSON
- Import workflow: n8n UI → ⋯ → Import from File
- Test execution: n8n UI → Execute Workflow (manual trigger)
- Validate JSON: `jq '.' workflow.json`

---

# Design Principles

All subflows must adhere to these foundational principles:

## 1. Single Responsibility
Each subflow should do one thing well. A subflow named TRACKER_READ should only read from the tracker, not also update or delete. This principle ensures:
- Easier testing and debugging
- Better reusability across different contexts
- Clearer understanding of component behavior

## 2. Explicit Contracts
All inputs, outputs, and behaviors must be explicitly defined. There should be no hidden side effects or implicit dependencies. Following the Design by Contract methodology:
- **Preconditions**: What must be true before invoking the subflow
- **Postconditions**: What will be true after successful execution
- **Invariants**: What remains constant throughout execution

## 3. Fail-Fast with Graceful Degradation
Subflows should validate inputs immediately and fail quickly with clear error messages when requirements are not met. However, they should also support graceful degradation where appropriate, allowing partial functionality when non-critical components fail.

## 4. Idempotency Where Possible
Read operations and many write operations should be idempotent, meaning multiple identical calls produce the same result. This is critical for retry logic and error recovery.

## 5. Observable Operations
All subflow operations must be observable through logging and metrics. This includes execution timing, success/failure status, and relevant contextual data.

## 6. Never Throw Unhandled Exceptions
Subflows must never throw unhandled exceptions. All errors must be caught, classified, and returned in a structured error response format.

---

# Naming Conventions

Consistent naming is essential for maintainability, discoverability, and team collaboration.

## Subflow Names

### Workflow Names (inside n8n)
Workflow names must follow the **SCREAMING_SNAKE_CASE** pattern with a clear functional description:

| Pattern | Description | Examples |
|---------|-------------|----------|
| DOMAIN_ACTION | Primary pattern for most subflows | TRACKER_READ, DRIVE_WRITE |
| DOMAIN_ACTION_QUALIFIER | When additional context is needed | EMAIL_SEND_TEMPLATE, CONFIG_LOAD_SERIES |
| API_WRAPPER | For external API integrations | CLAUDE_API_WRAPPER, WEB_SEARCH_WRAPPER |

### Folder Names (on filesystem)
Folder names must use **lowercase-with-hyphens**:
```
/workflows/tracker-read/          # folder name
  workflow.json                   # contains workflow named "TRACKER_READ"
```

### Domain Prefixes

| Prefix | Domain | Examples |
|--------|--------|----------|
| TRACKER_ | Google Sheets Master Tracker operations | TRACKER_READ, TRACKER_UPDATE |
| DRIVE_ | Google Drive file operations | DRIVE_FILE_MANAGER, DRIVE_READ |
| CONFIG_ | Configuration loading and management | CONFIG_LOADER, CONFIG_VALIDATE |
| EMAIL_ | Email notification operations | EMAIL_NOTIFIER, EMAIL_SEND |
| CLAUDE_ | Claude AI API operations | CLAUDE_API_WRAPPER |
| WEB_ | Web search and research operations | WEB_SEARCH_WRAPPER |
| CHAR_ | Character/narrator data operations | CHARACTER_LOADER |
| LOG_ | Logging and analytics operations | ANALYTICS_LOGGER |
| ERR_ | Error handling operations | ERROR_HANDLER |

## Parameter Naming

Parameters must use **camelCase** with clear, descriptive names that indicate purpose and type.

### Input Parameters
Input parameters follow the pattern: descriptiveName + typeSuffix

| Suffix/Prefix | Usage | Examples |
|---------------|-------|----------|
| *Id | Unique identifiers | topicId, rowId, executionId |
| *Path | File or folder paths | filePath, outputPath, folderPath |
| *Name | Human-readable names | seriesName, fileName, sheetName |
| is* | Boolean flags (questions) | isRequired, isRecursive, isDescending |
| has* | Boolean flags (possession) | hasHeader, hasAttachment |
| *Count | Numeric counts | maxCount, retryCount, partsCount |
| *List | Arrays/collections | filterList, columnList, excludeList |
| *Config | Configuration objects | seriesConfig, llmConfig, retryConfig |

### Input Parameter Examples

| Parameter Name | Type | Description | Example Value |
|----------------|------|-------------|---------------|
| topicId | string | Unique topic identifier | "1234567" |
| seriesId | string | Series identifier code | "SFA" |
| rowId | integer | Row number for updates | 42 |
| filePath | string | Path to file location | "/Content/3-Drafts/SFA/" |
| outputPath | string | Destination path | "/Content/4-Sanitized/SFA/" |
| fileName | string | Name of the file | "1234567_draft.md" |
| sheetName | string | Spreadsheet tab name | "Content_Status" |
| isRequired | boolean | Required flag | true |
| isRecursive | boolean | Search subfolders flag | false |
| hasHeader | boolean | Header row present | true |
| maxCount | integer | Maximum items to return | 100 |
| retryCount | integer | Number of retry attempts | 3 |
| partsCount | integer | Parts in series | 5 |
| filterList | array | Filter conditions | ["Approved", "Pending"] |
| columnList | array | Columns to return | ["Topic_ID", "Status"] |
| excludeList | array | Items to exclude | ["archived", "deleted"] |
| seriesConfig | object | Series configuration | { "name": "SFA", ... } |
| llmConfig | object | LLM settings | { "model": "claude-sonnet" } |
| retryConfig | object | Retry behavior settings | { "maxRetries": 3 } |

### Output Parameters

| Parameter Name | Type | Description | Example Value |
|----------------|------|-------------|---------------|
| success | boolean | Operation result | true |
| rowCount | integer | Count of returned rows | 15 |
| matchCount | integer | Number of matches found | 3 |
| fileId | string | Google Drive file ID | "1abc...xyz" |
| fileUrl | string | Direct link to file | "https://drive.google.com/..." |
| folderPath | string | Created folder path | "/Content/3-Drafts/SFA/" |
| createdAt | string | Creation timestamp (ISO) | "2026-01-12T10:30:00Z" |
| updatedAt | string | Last update timestamp | "2026-01-12T14:45:00Z" |
| durationMs | integer | Execution time in ms | 1250 |
| isValid | boolean | Validation result | true |
| hasMorePages | boolean | Pagination indicator | false |
| nextPageToken | string | Pagination token | "eyJwYWdlIjoy..." |
| rowList | array | List of returned rows | [{ topicId: "123", ... }] |
| errorList | array | List of errors (batch) | [{ rowId: 5, code: "..." }] |
| resultData | object | Primary result object | { rows: [...], meta: {...} } |
| errorDetails | object | Detailed error info | { code: "FILE_NOT_FOUND" } |

## Variable Naming

Internal workflow variables must use prefixes to indicate type:

| Prefix | Type | Examples |
|--------|------|----------|
| var_ | General variables | var_topicId, var_status |
| arr_ | Arrays/collections | arr_rows, arr_files |
| obj_ | Objects/dictionaries | obj_config, obj_response |
| bool_ | Booleans | bool_isValid, bool_hasData |
| num_ | Numbers | num_count, num_index |
| str_ | Strings | str_message, str_path |
| dt_ | Dates/timestamps | dt_created, dt_modified |

---

# Standard Response Structure

All subflows MUST return responses in this standardized format:

## Success Response
```json
{
  "success": true,
  "data": {
    // Actual result data here
    // Structure varies by operation
  },
  "metadata": {
    "executionId": "exec_123456",
    "durationMs": 1250,
    "timestamp": "2026-01-14T10:30:00Z",
    "version": "1.0.0"
  }
}
```

## Error Response
```json
{
  "success": false,
  "error": {
    "errorCode": "CATEGORY_SPECIFIC_CODE",
    "errorMessage": "Human-readable error message explaining what went wrong",
    "errorDetails": {
      // Additional context for debugging
      "parameter": "filePath",
      "providedValue": "/invalid/path",
      "expectedFormat": "/Content/[stage]/[series]/"
    }
  },
  "metadata": {
    "executionId": "exec_123457",
    "durationMs": 150,
    "timestamp": "2026-01-14T10:30:15Z",
    "version": "1.0.0"
  }
}
```

### Metadata Fields

All responses MUST include these metadata fields:

| Field | Type | Description |
|-------|------|-------------|
| executionId | string | Unique identifier for this execution |
| durationMs | integer | Execution time in milliseconds |
| timestamp | string | ISO-8601 timestamp of completion |
| version | string | Semantic version of the subflow |

---

# Error Handling Standards

## Error Code Taxonomy

All error codes follow the pattern: **CATEGORY_SPECIFIC_ISSUE**

### File Errors (FILE_*)

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| FILE_NOT_FOUND | Specified file does not exist | Verify filePath parameter |
| FOLDER_NOT_FOUND | Specified folder does not exist | Check folderPath or create folder |
| PERMISSION_DENIED | Insufficient permissions to access file | Check Google Drive sharing settings |
| FILE_TOO_LARGE | File exceeds size limit | Split file or increase limit |
| INVALID_FILE_TYPE | File type not supported | Use supported file format |
| FILE_LOCKED | File is locked by another process | Wait and retry |

### API Errors (API_*)

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| API_RATE_LIMIT | API rate limit exceeded | Wait and retry with backoff |
| API_TIMEOUT | API request timed out | Retry with increased timeout |
| API_AUTH_FAILED | API authentication failed | Refresh OAuth credentials |
| API_SERVICE_UNAVAILABLE | API service is unavailable | Retry after service recovery |
| API_INVALID_RESPONSE | API returned invalid response format | Check API version compatibility |
| API_QUOTA_EXCEEDED | API usage quota exceeded | Wait for quota reset |

### Data Errors (DATA_*)

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| DATA_VALIDATION_FAILED | Input data failed validation | Check input format |
| DATA_MISSING_REQUIRED | Required field is missing | Provide missing field |
| DATA_INVALID_TYPE | Field has incorrect data type | Convert to correct type |
| DATA_OUT_OF_RANGE | Value is outside acceptable range | Adjust value to valid range |
| DATA_DUPLICATE | Duplicate entry detected | Use unique identifier |
| DATA_PARSE_ERROR | Failed to parse data format | Verify data format |

### Configuration Errors (CONFIG_*)

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| CONFIG_NOT_FOUND | Configuration file not found | Create configuration file |
| CONFIG_INVALID_JSON | Configuration contains invalid JSON | Validate JSON syntax |
| CONFIG_MISSING_REQUIRED | Required configuration key missing | Add missing key |
| CONFIG_INVALID_VALUE | Configuration value is invalid | Update to valid value |
| CONFIG_INCOMPATIBLE_VERSION | Configuration version not compatible | Update configuration |

### Tracker-Specific Errors (TRACKER_*)

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| TRACKER_SHEET_NOT_FOUND | Sheet name does not exist | Verify sheetName parameter |
| TRACKER_NO_ROWS_FOUND | No rows match filter criteria | Adjust filter or check data |
| TRACKER_INVALID_FILTER | Filter format is incorrect | Check filterList structure |
| TRACKER_AUTH_FAILED | Google Sheets authentication failed | Refresh OAuth credentials |

## Retry Configuration

For API calls and external service interactions:

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| maxRetries | 3 | Maximum number of retry attempts |
| initialDelayMs | 2000 | Initial delay in milliseconds |
| backoffMultiplier | 2 | Multiplier for exponential backoff |
| maxDelayMs | 60000 | Maximum delay between retries |

### Retryable Error Codes
The following error codes should trigger automatic retry:
- API_RATE_LIMIT
- API_TIMEOUT
- API_SERVICE_UNAVAILABLE

### Non-Retryable Error Codes
The following error codes should NOT trigger retry:
- API_AUTH_FAILED
- DATA_VALIDATION_FAILED
- FILE_NOT_FOUND
- CONFIG_NOT_FOUND

---

# Design by Contract

Each subflow must document its contract using this format:

```javascript
/**
 * @subflow SUBFLOW_NAME
 * @version X.Y.Z
 * @description Brief description of what this subflow does
 * 
 * @precondition What must be true before invoking
 * @precondition Additional precondition
 * 
 * @postcondition What will be true after success
 * @postcondition Additional postcondition
 * 
 * @invariant What remains constant throughout
 * @invariant Additional invariant
 */
```

### Example Contract

```javascript
/**
 * @subflow TRACKER_READ
 * @version 1.0.0
 * @description Reads rows from the Content Pipeline Master Tracker
 * 
 * @precondition Google Sheets OAuth credentials are configured
 * @precondition Spreadsheet ID is valid and accessible
 * @precondition sheetName exists in the spreadsheet
 * 
 * @postcondition Returns array of rows matching criteria
 * @postcondition Each row includes accurate rowId for updates
 * @postcondition Response follows standard success/error format
 * 
 * @invariant Source spreadsheet is not modified
 * @invariant Execution metrics are recorded
 */
```

---

# Versioning Strategy

All subflows use **Semantic Versioning**: MAJOR.MINOR.PATCH

## Version Increment Rules

| Change Type | Version Part | Examples |
|-------------|--------------|----------|
| Breaking change (removed parameter, changed response structure) | MAJOR | 1.0.0 → 2.0.0 |
| New feature (new operation, optional parameter) | MINOR | 1.0.0 → 1.1.0 |
| Bug fix (logic correction, improved error message) | PATCH | 1.0.0 → 1.0.1 |

### Breaking Changes (MAJOR)
- Removing a required parameter
- Changing response structure
- Renaming parameters
- Changing parameter types
- Removing an operation

### New Features (MINOR)
- Adding new optional parameters
- Adding new operations
- Adding new error codes
- Enhancing existing functionality (backward compatible)

### Bug Fixes (PATCH)
- Fixing logic errors
- Improving error messages
- Performance optimizations
- Documentation updates

---

# Input Validation Requirements

All subflows MUST validate inputs before processing. Include a validation node that checks:

## Required Parameter Validation
```javascript
// Check for missing required parameters
const requiredParams = ['sheetName', 'topicId'];
const missingParams = requiredParams.filter(param => !$input.item.json[param]);

if (missingParams.length > 0) {
  return [{
    json: {
      success: false,
      error: {
        errorCode: 'DATA_MISSING_REQUIRED',
        errorMessage: `Missing required parameters: ${missingParams.join(', ')}`,
        errorDetails: { missingParams }
      },
      metadata: {
        executionId: $execution.id,
        timestamp: new Date().toISOString(),
        version: '1.0.0'
      }
    }
  }];
}
```

## Type Validation
```javascript
// Check parameter types
if (typeof sheetName !== 'string') {
  return [{
    json: {
      success: false,
      error: {
        errorCode: 'DATA_INVALID_TYPE',
        errorMessage: 'Parameter sheetName must be a string',
        errorDetails: {
          parameter: 'sheetName',
          expectedType: 'string',
          receivedType: typeof sheetName
        }
      },
      metadata: {
        executionId: $execution.id,
        timestamp: new Date().toISOString(),
        version: '1.0.0'
      }
    }
  }];
}
```

## Range Validation
```javascript
// Check value ranges
if (maxCount < 1 || maxCount > 1000) {
  return [{
    json: {
      success: false,
      error: {
        errorCode: 'DATA_OUT_OF_RANGE',
        errorMessage: 'Parameter maxCount must be between 1 and 1000',
        errorDetails: {
          parameter: 'maxCount',
          providedValue: maxCount,
          minValue: 1,
          maxValue: 1000
        }
      },
      metadata: {
        executionId: $execution.id,
        timestamp: new Date().toISOString(),
        version: '1.0.0'
      }
    }
  }];
}
```

---

# Approved n8n Nodes Only

Use only the following node types without explicit approval:

## Native Nodes
- HTTP Request
- Code (JavaScript)
- Set
- If / Switch
- Merge
- Split In Batches
- Wait
- Execute Workflow (for calling subflows)

## Google Nodes
- Google Sheets
- Google Drive

## AI Nodes
- Claude (via native Claude node)
- OpenAI (via native OpenAI node)

## Publishing Nodes
- WordPress

## Community Nodes
**NO** community nodes without explicit approval from project owner.

---

# Code Node Guidelines

When using Code nodes in n8n:

## JavaScript Best Practices
- Use ES6+ syntax
- No external npm packages (not available in n8n Code nodes)
- All async operations wrapped in try/catch
- Always return arrays for n8n item format: `return [{ json: { ... } }]`

## Error Handling in Code Nodes
```javascript
try {
  // Your logic here
  const result = await someOperation();
  
  return [{
    json: {
      success: true,
      data: result,
      metadata: {
        executionId: $execution.id,
        durationMs: Date.now() - startTime,
        timestamp: new Date().toISOString(),
        version: '1.0.0'
      }
    }
  }];
} catch (error) {
  return [{
    json: {
      success: false,
      error: {
        errorCode: 'OPERATION_FAILED',
        errorMessage: error.message,
        errorDetails: {
          stack: error.stack,
          originalError: error.toString()
        }
      },
      metadata: {
        executionId: $execution.id,
        durationMs: Date.now() - startTime,
        timestamp: new Date().toISOString(),
        version: '1.0.0'
      }
    }
  }];
}
```

## Accessing Input Data
```javascript
// Access input from previous node
const inputData = $input.item.json;
const topicId = inputData.topicId;
const sheetName = inputData.sheetName;
```

## Accessing Multiple Items
```javascript
// Process all input items
const items = $input.all();
const results = items.map(item => {
  // Process each item
  return {
    json: {
      // processed data
    }
  };
});
return results;
```

---

# Workflow JSON Best Practices

## Version Control
- Export workflow after every significant change
- Filename: `workflow.json` (versioning via git)
- Git commit message: describe logic change, not "updated workflow"
- Example: "Add input validation for topicId parameter" not "Updated workflow"

## Security
- **Never commit credentials** - use n8n credential store
- Use environment variables for configuration
- Store sensitive data in n8n credentials manager

## Execution Settings
Include in workflow settings:
```json
{
  "settings": {
    "executionOrder": "v1",
    "saveExecutionProgress": true,
    "saveManualExecutions": true
  }
}
```

---

# Documentation Requirements

Each subflow folder MUST contain a comprehensive README.md following this template:

## README.md Template

```markdown
# [SUBFLOW_NAME]

## Overview
**Version**: X.Y.Z  
**Purpose**: One sentence description of what this subflow does

## Contract Specification

### Preconditions
- Precondition 1
- Precondition 2

### Postconditions
- Postcondition 1
- Postcondition 2

### Invariants
- Invariant 1
- Invariant 2

## Operations

### [operation_name]
Brief description of the operation

**Input Parameters:**
| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| paramName | type | Yes/No | value | Description |

**Output Schema:**
```json
{
  "success": true,
  "data": {
    // describe structure
  },
  "metadata": {
    "executionId": "string",
    "durationMs": 0,
    "timestamp": "ISO-8601",
    "version": "X.Y.Z"
  }
}
```

**Error Codes:**
| Code | Description | Recovery Action |
|------|-------------|-----------------|
| CODE_1 | Description | What to do |

## Usage Examples

### Example 1: [scenario name]
```json
// Input
{
  "parameter1": "value1",
  "parameter2": "value2"
}

// Output
{
  "success": true,
  "data": {
    // result
  },
  "metadata": { ... }
}
```

## Dependencies
- **Credentials Required**: List credentials needed
- **External Services**: Google Sheets, Claude API, etc.
- **Other Subflows**: List any subflow dependencies

## Testing
- Test case 1 description
- Test case 2 description

## Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-01-14 | Initial release |
```

---

# Testing Requirements

All subflows must pass these testing requirements before deployment:

## Unit Tests
- Test with valid inputs → verify success response
- Test with missing required parameters → verify DATA_MISSING_REQUIRED error
- Test with invalid parameter types → verify DATA_INVALID_TYPE error
- Test with out-of-range values → verify DATA_OUT_OF_RANGE error
- Verify response structure matches specification

## Error Handling Tests
- Test API failure scenarios (use mocked responses)
- Verify error response structure matches specification
- Verify appropriate error codes are returned
- Test retry logic with retryable errors

## Integration Tests
- Test with actual API credentials (staging environment)
- Test end-to-end data flows
- Test with realistic data volumes
- Verify retry logic under load
- Test idempotency (for applicable operations)

## Test Documentation
Each test must document:
- Test case ID and name
- Input data and expected output
- Pass/fail criteria
- Dependencies and prerequisites

---

# Implementation Checklist

Use this checklist when implementing a new subflow to ensure compliance:

## Design Phase
- [ ] Single responsibility principle verified
- [ ] Operations and parameters defined
- [ ] Naming conventions applied (SCREAMING_SNAKE_CASE for workflow, camelCase for parameters)
- [ ] Preconditions documented
- [ ] Postconditions documented
- [ ] Invariants documented
- [ ] Error codes defined from taxonomy
- [ ] Semantic version assigned

## Implementation Phase
- [ ] Folder created with lowercase-with-hyphens naming
- [ ] Workflow created with SCREAMING_SNAKE_CASE naming
- [ ] Input validation implemented with proper error codes
- [ ] Standard response structure used (success/error with metadata)
- [ ] All errors caught and classified with taxonomy codes
- [ ] Retry logic implemented for API calls (retryable errors only)
- [ ] Logging added for observability
- [ ] Execution metadata tracked (executionId, durationMs, timestamp, version)
- [ ] Variables follow prefix conventions (var_, arr_, obj_, etc.)

## Testing Phase
- [ ] Unit tests written and passing
- [ ] Error handling tests written and passing
- [ ] Integration tests written and passing
- [ ] Contract compliance verified (preconditions/postconditions)
- [ ] Idempotency verified (where applicable)

## Documentation Phase
- [ ] README.md created following template
- [ ] Interface specification complete with all parameters
- [ ] Contract specification documented
- [ ] Usage examples provided
- [ ] Error codes documented with recovery actions
- [ ] Dependencies listed
- [ ] Changelog updated
- [ ] Version number in workflow and documentation match

## Deployment Phase
- [ ] Workflow JSON exported to version control
- [ ] Git commit with descriptive message (not "updated workflow")
- [ ] Tested in staging environment
- [ ] Deployed to production
- [ ] Monitoring verified
- [ ] No credentials in exported JSON

---

# Human Checkpoint Requirements

## When Claude Must Wait for Approval
- Implementation plans in `/planning/` require approval before coding
- Breaking changes (MAJOR version bumps) require approval
- Introduction of new error codes not in taxonomy

## Error Notifications
All error notifications must include:
- Clear description of what went wrong
- Specific error code from taxonomy
- Actionable remediation steps
- Relevant context for debugging

---

# Quick Reference Card

## Naming Quick Reference
| Element | Convention | Example |
|---------|------------|---------|
| Workflow Name | SCREAMING_SNAKE_CASE | TRACKER_READ, DRIVE_FILE_MANAGER |
| Folder Name | lowercase-with-hyphens | tracker-read, drive-file-manager |
| Parameter (input) | camelCase + suffix | topicId, filePath, isRequired |
| Parameter (output) | camelCase + suffix | rowCount, fileUrl, hasMorePages |
| Variable | prefix_camelCase | var_topicId, arr_rows, obj_config |
| Error Code | CATEGORY_ISSUE | FILE_NOT_FOUND, API_TIMEOUT |

## Response Structure Quick Reference

**Success:**
```json
{ 
  "success": true, 
  "data": {...}, 
  "metadata": {
    "executionId": "string",
    "durationMs": 0,
    "timestamp": "ISO-8601",
    "version": "X.Y.Z"
  }
}
```

**Error:**
```json
{ 
  "success": false, 
  "error": {
    "errorCode": "CATEGORY_ISSUE",
    "errorMessage": "description",
    "errorDetails": {...}
  },
  "metadata": {
    "executionId": "string",
    "durationMs": 0,
    "timestamp": "ISO-8601",
    "version": "X.Y.Z"
  }
}
```

## Version Increment Quick Reference
| Change | Version Part | Example |
|--------|--------------|---------|
| Breaking change (removed parameter, changed structure) | MAJOR | 1.0.0 → 2.0.0 |
| New feature (new operation, optional parameter) | MINOR | 1.0.0 → 1.1.0 |
| Bug fix (logic correction, improved message) | PATCH | 1.0.0 → 1.0.1 |

## Retry Configuration Quick Reference
- **Max Retries**: 3
- **Initial Delay**: 2000ms
- **Backoff Multiplier**: 2x
- **Max Delay**: 60000ms
- **Retryable Codes**: API_RATE_LIMIT, API_TIMEOUT, API_SERVICE_UNAVAILABLE

---

# Additional Guidelines

## Subflow Composition
- Subflows can call other subflows using the Execute Workflow node
- Always handle errors from called subflows
- Pass executionId through subflow chain for traceability

## Performance Considerations
- Batch operations when possible to reduce API calls
- Use pagination for large result sets
- Implement caching for frequently accessed configuration

## Monitoring and Observability
- Log all subflow invocations with executionId
- Track execution duration in metadata
- Record error rates and types for analysis

---

*End of CLAUDE.md*
