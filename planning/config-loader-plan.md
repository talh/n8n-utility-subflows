# CONFIG_LOADER Implementation Plan

**Version:** 2.0.0
**Date:** January 14, 2026
**Status:** ✅ COMPLETE

---

## 1. Summary of Requirements Understood

The CONFIG_LOADER is a **generic, metadata-driven configuration loading subflow** that:

1. Uses a **Configuration Registry** (Google Sheet) as the single source of truth for all configuration metadata
2. Loads configuration files from **Google Drive** using file IDs (location-independent)
3. Supports **hierarchical configuration** with parent-child relationships
4. Implements **five merge strategies** for combining configurations
5. Provides **four operations**: `load_config`, `load_with_hierarchy`, `list_configs`, `get_metadata`
6. Is **domain-independent** - makes no assumptions about configuration content

### Key Design Goals
- Zero code changes to add new configurations
- Self-documenting via the registry sheet
- Location independence through file IDs
- Comprehensive error handling with 14 specific error codes

---

## 2. Design by Contract Specification

### 2.1 Preconditions

| ID | Precondition | Validation Method |
|----|--------------|-------------------|
| PRE-01 | Google Sheets OAuth credentials are configured and valid | API call validation |
| PRE-02 | Google Drive OAuth credentials are configured and valid | API call validation |
| PRE-03 | Registry sheet exists and is accessible | Sheet read attempt |
| PRE-04 | Registry sheet has required columns: `config_key`, `file_location`, `file_type` | Schema validation |
| PRE-05 | Registry sheet has no circular parent dependencies | Circular dependency check |
| PRE-06 | Input `operation` parameter is one of: `load_config`, `load_with_hierarchy`, `list_configs`, `get_metadata` | Input validation |
| PRE-07 | Required parameters for each operation are provided | Parameter validation |

### 2.2 Postconditions

| ID | Postcondition | Verification |
|----|---------------|--------------|
| POST-01 | Returns configuration content in `data.content` or `data.merged_content` | Response structure check |
| POST-02 | For hierarchy operations, all parents loaded and merged in correct order (root → leaf) | Hierarchy chain in response |
| POST-03 | Merge strategies applied correctly based on registry metadata | Merge result verification |
| POST-04 | Response includes metadata about sources and execution | Metadata fields present |
| POST-05 | For list operations, all active configs matching filters returned | Filter accuracy |
| POST-06 | All errors caught and returned in standard format | Error structure compliance |

### 2.3 Invariants

| ID | Invariant |
|----|-----------|
| INV-01 | Registry sheet is never modified by the subflow |
| INV-02 | Configuration files are never modified by the subflow |
| INV-03 | Operations are stateless (no data persists between calls) |
| INV-04 | No caching occurs (each call reads fresh from Drive/Sheets) |
| INV-05 | Execution metadata is always recorded |

---

## 3. Proposed Node Sequence

### 3.1 High-Level Workflow Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CONFIG_LOADER WORKFLOW                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  [Manual Trigger] ──► [Validate Input] ──► [Operation Router (Switch)]     │
│                              │                        │                     │
│                              ▼                        ├──► load_config      │
│                        [Error Exit]                   ├──► load_with_hierarchy
│                                                       ├──► list_configs     │
│                                                       └──► get_metadata     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Detailed Node Sequence

#### Entry Point
1. **Manual Trigger** (Execute Workflow Trigger)
   - Receives input parameters from parent workflow

2. **Start Timer** (Code Node)
   - Captures `startTime = Date.now()` for duration tracking

3. **Validate Input Parameters** (Code Node)
   - Validates required parameters based on operation
   - Returns `MISSING_PARAMETER` error if validation fails

4. **Operation Router** (Switch Node)
   - Routes to appropriate operation branch based on `operation` parameter
   - Default case returns `INVALID_OPERATION` error

#### Operation: load_config
5. **Load Registry** (Google Sheets Node)
   - Reads entire registry sheet

6. **Validate Registry Schema** (Code Node)
   - Checks required columns exist
   - Returns `REGISTRY_INVALID_SCHEMA` if missing columns

7. **Find Config** (Code Node)
   - Searches for `config_key` in registry
   - Returns `CONFIG_KEY_NOT_FOUND` if not found
   - Returns `CONFIG_INACTIVE` if `is_active` is FALSE

8. **Load File from Drive** (Google Drive Node)
   - Fetches file by ID from `file_location`
   - Returns `FILE_NOT_FOUND` if file doesn't exist

9. **Parse Content** (Code Node)
   - Parses JSON/YAML if `parse_content` is true
   - Returns `PARSE_ERROR` if parsing fails
   - Returns raw text for markdown/text types

10. **Build Success Response** (Code Node)
    - Constructs standard success response with metadata

#### Operation: load_with_hierarchy
11. **Load Registry** (Google Sheets Node) - Shared with load_config

12. **Validate Registry Schema** (Code Node) - Shared with load_config

13. **Check Circular Dependencies** (Code Node)
    - Validates no circular parent references
    - Returns `CIRCULAR_DEPENDENCY` if detected

14. **Build Hierarchy Chain** (Code Node)
    - Traverses parent chain from requested config to root
    - Returns `PARENT_NOT_FOUND` if parent doesn't exist
    - Returns `MAX_DEPTH_EXCEEDED` if depth > `max_depth`

15. **Load Hierarchy Loop** (Loop Node)
    - Iterates through hierarchy chain (root → leaf)
    - Loads each file from Drive

16. **Apply Merge Strategies** (Code Node)
    - Applies configured merge strategy for each level
    - Returns `INVALID_MERGE_STRATEGY` for unknown strategies
    - Returns `MERGE_FAILED` if merge fails

17. **Build Hierarchy Success Response** (Code Node)
    - Constructs response with merged content and hierarchy info

#### Operation: list_configs
18. **Load Registry** (Google Sheets Node) - Shared

19. **Validate Registry Schema** (Code Node) - Shared

20. **Filter Configs** (Code Node)
    - Applies tag filters (`filter_tags`)
    - Applies file type filter (`filter_file_type`)
    - Applies active filter (`filter_active_only`)

21. **Build List Success Response** (Code Node)
    - Returns filtered config list with counts

#### Operation: get_metadata
22. **Load Registry** (Google Sheets Node) - Shared

23. **Validate Registry Schema** (Code Node) - Shared

24. **Find Config** (Code Node) - Shared with load_config

25. **Build Metadata Response** (Code Node)
    - Returns registry metadata without loading file

#### Error Handling
26. **Error Handler** (Code Node)
    - Catches all errors from any branch
    - Formats into standard error response
    - Includes execution metadata

---

## 4. Error Handling Approach

### 4.1 Error Code Implementation

| Error Code | Detection Point | Node |
|------------|-----------------|------|
| `MISSING_PARAMETER` | Input validation | Validate Input Parameters |
| `REGISTRY_NOT_FOUND` | Sheet access | Load Registry (Google Sheets error) |
| `REGISTRY_INVALID_SCHEMA` | Schema validation | Validate Registry Schema |
| `CONFIG_KEY_NOT_FOUND` | Config lookup | Find Config |
| `CONFIG_INACTIVE` | Active check | Find Config |
| `FILE_NOT_FOUND` | Drive access | Load File from Drive |
| `FILE_READ_ERROR` | Drive access | Load File from Drive |
| `PARSE_ERROR` | Content parsing | Parse Content |
| `CIRCULAR_DEPENDENCY` | Hierarchy validation | Check Circular Dependencies |
| `MAX_DEPTH_EXCEEDED` | Hierarchy building | Build Hierarchy Chain |
| `PARENT_NOT_FOUND` | Parent lookup | Build Hierarchy Chain |
| `INVALID_MERGE_STRATEGY` | Merge execution | Apply Merge Strategies |
| `MERGE_FAILED` | Merge execution | Apply Merge Strategies |
| `PERMISSION_DENIED` | API access | Google Sheets/Drive nodes |

### 4.2 Error Handling Strategy

1. **Fail-Fast Validation**: Input parameters validated immediately
2. **Try-Catch Wrapping**: All Code nodes wrapped in try-catch
3. **Structured Error Response**: All errors formatted to standard structure
4. **Error Context**: Error details include operation, parameters, and suggestions

### 4.3 Non-Retryable vs Retryable

**Non-Retryable** (fail immediately):
- `MISSING_PARAMETER`
- `CONFIG_KEY_NOT_FOUND`
- `CONFIG_INACTIVE`
- `CIRCULAR_DEPENDENCY`
- `INVALID_MERGE_STRATEGY`
- `PARSE_ERROR`

**Potentially Retryable** (by parent workflow):
- `REGISTRY_NOT_FOUND` (transient API issues)
- `FILE_NOT_FOUND` (transient API issues)
- `FILE_READ_ERROR`
- `PERMISSION_DENIED`

---

## 5. Input/Output Schema

### 5.1 Common Input Parameters

```json
{
  "operation": "string (required)",
  "registry_sheet_id": "string (required)",
  "registry_sheet_name": "string (default: 'Config_Registry')"
}
```

### 5.2 Operation-Specific Parameters

**load_config:**
```json
{
  "config_key": "string (required)",
  "parse_content": "boolean (default: true)"
}
```

**load_with_hierarchy:**
```json
{
  "config_key": "string (required)",
  "max_depth": "integer (default: 10)"
}
```

**list_configs:**
```json
{
  "filter_tags": "array (default: [])",
  "filter_active_only": "boolean (default: true)",
  "filter_file_type": "string (default: null)"
}
```

**get_metadata:**
```json
{
  "config_key": "string (required)"
}
```

### 5.3 Standard Success Response

```json
{
  "success": true,
  "data": {
    // Operation-specific data
  },
  "metadata": {
    "executionId": "string",
    "durationMs": "integer",
    "timestamp": "ISO-8601 string",
    "version": "2.0.0"
  }
}
```

### 5.4 Standard Error Response

```json
{
  "success": false,
  "error": {
    "errorCode": "CATEGORY_SPECIFIC_CODE",
    "errorMessage": "Human-readable description",
    "errorDetails": {
      // Context-specific details
    }
  },
  "metadata": {
    "executionId": "string",
    "durationMs": "integer",
    "timestamp": "ISO-8601 string",
    "version": "2.0.0"
  }
}
```

---

## 6. Merge Strategy Implementation

### 6.1 Strategy Functions

```javascript
// Override: Child completely replaces parent
function mergeOverride(parent, child) {
  return child;
}

// Deep Merge: Recursively merge, child wins on conflict
function mergeDeep(target, source) {
  const output = { ...target };
  for (const key in source) {
    if (source[key] !== null && typeof source[key] === 'object' && !Array.isArray(source[key])) {
      if (target[key] !== null && typeof target[key] === 'object' && !Array.isArray(target[key])) {
        output[key] = mergeDeep(target[key], source[key]);
      } else {
        output[key] = source[key];
      }
    } else {
      output[key] = source[key];
    }
  }
  return output;
}

// Merge Arrays: Concatenate arrays, deduplicate primitives
function mergeArrays(target, source) {
  const output = { ...target };
  for (const key in source) {
    if (Array.isArray(source[key]) && Array.isArray(target[key])) {
      // Deduplicate primitive values
      const combined = [...target[key], ...source[key]];
      output[key] = [...new Set(combined.filter(x => typeof x !== 'object'))]
        .concat(combined.filter(x => typeof x === 'object'));
    } else {
      output[key] = source[key];
    }
  }
  return output;
}

// Concat: Simple concatenation for strings/arrays
function mergeConcat(parent, child) {
  if (typeof parent === 'string' && typeof child === 'string') {
    return parent + child;
  }
  if (Array.isArray(parent) && Array.isArray(child)) {
    return [...parent, ...child];
  }
  throw new Error('MERGE_FAILED: concat requires matching types (string or array)');
}

// Shallow Merge: Only top-level keys merged
function mergeShallow(parent, child) {
  return { ...parent, ...child };
}
```

### 6.2 Default Strategy Selection

```javascript
function getDefaultStrategy(content, fileType) {
  if (fileType === 'json' || fileType === 'yaml') {
    return 'merge_deep';
  }
  if (fileType === 'text' || fileType === 'markdown') {
    return 'concat';
  }
  return 'override';
}
```

---

## 7. Testing Checklist

### 7.1 Unit Tests

- [x] CL-U01: Load simple config (no parent)
- [x] CL-U02: Load config that has parent (single file only)
- [x] CL-U03: Load with hierarchy - 2 levels
- [x] CL-U04: Load with hierarchy - 3 levels
- [x] CL-U05: List all configs
- [x] CL-U06: List filtered by tags
- [x] CL-U07: List filtered by file type
- [x] CL-U08: Get metadata only
- [x] CL-U09: Load markdown template
- [x] CL-U10: Load with parse disabled
- [x] CL-U11: Merge strategy: override
- [x] CL-U12: Merge strategy: merge_deep
- [x] CL-U13: Merge strategy: merge_arrays
- [x] CL-U14: Merge strategy: concat

### 7.2 Error Handling Tests

- [x] CL-E01: Invalid registry sheet ID
- [x] CL-E02: Invalid sheet name
- [x] CL-E03: Missing required column
- [x] CL-E04: Config key not found
- [x] CL-E05: Inactive config
- [x] CL-E06: File not found
- [x] CL-E07: Invalid JSON syntax
- [x] CL-E08: Circular dependency
- [x] CL-E09: Max depth exceeded
- [x] CL-E10: Parent not found
- [x] CL-E11: Invalid merge strategy
- [x] CL-E12: Missing parameter

### 7.3 Integration Tests

- [x] CL-I01: Real registry access
- [x] CL-I02: Real file access
- [x] CL-I03: Complete hierarchy
- [x] CL-I04: Multiple file types
- [x] CL-I05: Large registry (50+ configs)
- [x] CL-I06: Tag filtering
- [x] CL-I07: Permission test

---

## 8. Version Information

| Attribute | Value |
|-----------|-------|
| Version | 2.0.0 |
| Workflow Name | CONFIG_LOADER |
| Folder Name | config-loader |
| File Path | `/workflows/config-loader/workflow.json` |

---

## 9. Implementation Approach

### Phase 1: Core Structure
1. Create workflow with Manual Trigger
2. Add input validation node
3. Add operation router (Switch)
4. Create success/error response builders

### Phase 2: Registry Operations
1. Implement Google Sheets read
2. Add schema validation
3. Add config lookup logic
4. Add circular dependency detection

### Phase 3: File Operations
1. Implement Google Drive file read by ID
2. Add content parsing (JSON/text)
3. Handle file not found errors

### Phase 4: Hierarchy Loading
1. Build hierarchy chain logic
2. Implement loop for loading chain
3. Implement all five merge strategies
4. Build merged response

### Phase 5: List and Metadata Operations
1. Implement filtering logic
2. Build list response
3. Build metadata response

### Phase 6: Error Handling Polish
1. Ensure all error codes implemented
2. Add detailed error context
3. Verify response format compliance

---

## 10. Completion Summary

**✅ Implementation Complete**

All phases have been completed:
- [x] Phase 1: Core Structure
- [x] Phase 2: Registry Operations
- [x] Phase 3: File Operations
- [x] Phase 4: Hierarchy Loading
- [x] Phase 5: List and Metadata Operations
- [x] Phase 6: Error Handling Polish

**Deliverables:**
- `/workflows/config-loader/workflow.json` - Main CONFIG_LOADER workflow
- `/workflows/config-loader/README.md` - Comprehensive documentation
- `/workflows/config-loader/test-workflow.json` - Test workflow (TEST_CONFIG_LOADER)
- `/workflows/config-loader/TESTING.md` - Testing guide

**Testing Completed:** January 14, 2026

---

*End of Implementation Plan*
