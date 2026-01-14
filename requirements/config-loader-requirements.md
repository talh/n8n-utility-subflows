# CONFIG_LOADER Subflow Requirements

**Document Version:** 2.0  
**Date:** January 14, 2026  
**Status:** Draft - Pending Approval  
**Subflow Name:** CONFIG_LOADER  
**Category:** Configuration  
**Dependencies:** Google Sheets API, Google Drive API

---

## Table of Contents

1. [Purpose and Motivation](#1-purpose-and-motivation)
2. [Subflow Identity](#2-subflow-identity)
3. [Architecture Overview](#3-architecture-overview)
4. [Configuration Registry Schema](#4-configuration-registry-schema)
5. [Operations Specification](#5-operations-specification)
6. [Input/Output Contracts](#6-inputoutput-contracts)
7. [Error Handling](#7-error-handling)
8. [Merge Strategies](#8-merge-strategies)
9. [Design by Contract](#9-design-by-contract)
10. [Test Requirements](#10-test-requirements)
11. [Implementation Notes](#11-implementation-notes)
12. [Success Criteria](#12-success-criteria)

---

## 1. Purpose and Motivation

### 1.1 Problem Statement

Modern automation pipelines require flexible configuration management that:
- Supports multiple configuration sources (JSON files, markdown templates, plain text)
- Enables hierarchical configuration with inheritance and overrides
- Allows configuration metadata to be centrally managed
- Makes no assumptions about the domain or structure of configurations
- Can be extended with new configurations without code changes

### 1.2 Traditional Approach Issues

Hardcoded configuration loaders suffer from:
- **Inflexibility**: Adding new configs requires code changes
- **Domain coupling**: Loader knows about specific business concepts (series, stages, etc.)
- **Path hardcoding**: File locations embedded in code
- **Limited reusability**: Can't be used for other projects or domains
- **Difficult evolution**: Schema changes require code updates

### 1.3 Generic Solution

The **CONFIG_LOADER** subflow uses a **Configuration Registry** (a Google Sheet) as metadata that defines:
- What configurations exist
- Where each configuration is stored (Google Drive file IDs)
- How configurations relate to each other (parent/child relationships)
- How configurations should be merged (merge strategies)
- What type of content each configuration contains

This metadata-driven approach allows:
- **Zero code changes** to add new configurations
- **Complete flexibility** in configuration structure
- **Domain independence** - works for any project
- **Self-documenting** - the registry sheet describes all configs
- **Easy maintenance** - update file IDs and strategies in one place
- **Location independence** - files can be moved/renamed without breaking references

---

## 2. Subflow Identity

| Attribute | Value |
|-----------|-------|
| **Subflow Name** | CONFIG_LOADER |
| **Workflow Name (n8n)** | CONFIG_LOADER |
| **Folder Name** | config-loader |
| **Version** | 2.0.0 |
| **Category** | Configuration |
| **Dependencies** | Google Sheets API, Google Drive API, Google OAuth credentials |
| **File Location** | `/workflows/config-loader/` |

---

## 3. Architecture Overview

### 3.1 High-Level Design

```
┌─────────────────────────────────────────────────────────────┐
│                     PARENT WORKFLOW                          │
│  Needs configuration for "llm_stage_outline"                │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                   CONFIG_LOADER SUBFLOW                      │
│                                                              │
│  INPUT: master_config_id (Google Sheet ID)                  │
│                                                              │
│  1. Read Configuration Registry (Google Sheet)              │
│  2. Look up config_key = "llm_stage_outline"                │
│  3. Find: file_id, parent_config, merge_strategy            │
│  4. Load parent config "llm_default" (if exists)            │
│  5. Load requested config from Drive by file_id             │
│  6. Apply merge_strategy to combine parent + child          │
│  7. Return merged configuration                             │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
         ┌────────────────────────────┐
         │  Configuration Registry    │
         │  (Google Sheet)            │
         │                            │
         │  Config_Key | File_ID      │
         │  ---------- | --------     │
         │  llm_default| 1abc...xyz   │
         │  llm_stage_*| 1def...uvw   │
         └────────────────────────────┘
                      │
                      ▼
         ┌────────────────────────────┐
         │  Google Drive              │
         │  Configuration Files       │
         │                            │
         │  Files accessed by ID      │
         │  (location independent)    │
         │                            │
         └────────────────────────────┘
```

### 3.2 Key Concepts

**Configuration Registry**: A Google Sheet that acts as a metadata catalog of all available configurations. Each row describes one configuration.

**Config Key**: A unique identifier for a configuration (e.g., `llm_default`, `sanitization_sfa`, `prompt_outline_tl`).

**Hierarchical Loading**: Configurations can have parent configurations. The loader automatically loads and merges the entire hierarchy.

**Merge Strategies**: Defines how parent and child configurations combine (override, merge_deep, merge_arrays, concat, etc.).

**Domain Independence**: The loader makes no assumptions about what configurations represent. It's purely a generic config loading mechanism.

---

## 4. Configuration Registry Schema

### 4.1 Registry Sheet Structure

The Configuration Registry is a Google Sheet with the following columns:

| Column Name | Type | Required | Description | Example Value |
|-------------|------|----------|-------------|---------------|
| `config_key` | String | Yes | Unique identifier for this configuration | `llm_default` |
| `description` | String | No | Human-readable description | `Default LLM settings for all stages` |
| `file_location` | String | Yes | Google Drive file ID | `1abc2def3ghi4jkl5mno6pqr7stu8vwx9yz` |
| `file_type` | String | Yes | File format | `json`, `markdown`, `text`, `yaml` |
| `parent_config_key` | String | No | Config key of parent (for inheritance) | `llm_default` |
| `merge_strategy` | String | No | How to merge with parent | `override`, `merge_deep`, `merge_arrays`, `concat` |
| `is_active` | Boolean | No | Whether config is currently active | `TRUE`, `FALSE` |
| `tags` | String | No | Comma-separated tags for filtering | `llm,stage,outline` |
| `created_date` | Date | No | When config was added | `2026-01-14` |
| `updated_date` | Date | No | Last update to this registry entry | `2026-01-14` |
| `notes` | String | No | Additional notes | `Used by Stage 2 workflow` |

### 4.2 Example Registry Content

| config_key | description | file_location | file_type | parent_config_key | merge_strategy | is_active | tags |
|------------|-------------|---------------|-----------|-------------------|----------------|-----------|------|
| `llm_default` | Default LLM configuration | `1abc2def3ghi4jkl5mno6pqr7stu8vwx` | json | - | - | TRUE | llm,default |
| `llm_stage_outline` | LLM config for outline stage | `2bcd3efg4hij5klm6nop7qrs8tuv9wxy` | json | `llm_default` | merge_deep | TRUE | llm,stage,outline |
| `llm_series_tl_content` | TL series content generation | `3cde4fgh5ijk6lmn7opq8rst9uvw0xyz` | json | `llm_stage_content` | merge_deep | TRUE | llm,series,tl,content |
| `series_sfa` | SFA series definition | `4def5ghi6jkl7mno8pqr9stu0vwx1yza` | json | - | - | TRUE | series,sfa |
| `series_tl` | Troubled Leaders series def | `5efg6hij7klm8nop9qrs0tuv1wxy2zab` | json | - | - | TRUE | series,tl |
| `sanitization_global` | Global sanitization rules | `6fgh7ijk8lmn9opq0rst1uvw2xyz3abc` | json | - | - | TRUE | sanitization,global |
| `sanitization_sfa` | SFA-specific sanitization | `7ghi8jkl9mno0pqr1stu2vwx3yza4bcd` | json | `sanitization_global` | merge_arrays | TRUE | sanitization,sfa |
| `prompt_sfa_outline` | SFA outline generation prompt | `8hij9klm0nop1qrs2tuv3wxy4zab5cde` | markdown | - | - | TRUE | prompt,sfa,outline |
| `prompt_sfa_content` | SFA content generation prompt | `9ijk0lmn1opq2rst3uvw4xyz5abc6def` | markdown | - | - | TRUE | prompt,sfa,content |
| `quality_rubric_sfa` | SFA quality scoring rubric | `0jkl1mno2pqr3stu4vwx5yza6bcd7efg` | json | - | - | TRUE | quality,rubric,sfa |
| `disclaimer_sfa` | SFA legal disclaimer | `1klm2nop3qrs4tuv5wxy6zab7cde8fgh` | text | - | - | TRUE | disclaimer,sfa |

### 4.3 Registry Sheet Requirements

1. **Sheet Name**: The sheet name within the spreadsheet (default: `Config_Registry`)
2. **Header Row**: First row must contain column names exactly as specified
3. **Unique Keys**: `config_key` must be unique across all rows
4. **Active Records**: Only rows where `is_active` = TRUE are considered
5. **Parent Validation**: If `parent_config_key` is specified, it must reference an existing config_key
6. **Circular References**: Parent relationships must not create circular dependencies

---

## 5. Operations Specification

The CONFIG_LOADER provides four operations:

| Operation | Purpose |
|-----------|---------|
| `load_config` | Load a single configuration by key |
| `load_with_hierarchy` | Load config and merge with all parents |
| `list_configs` | List available configurations (optionally filtered) |
| `get_metadata` | Get registry metadata for a config without loading content |

---

## 6. Input/Output Contracts

### 6.1 Operation: `load_config`

Loads a single configuration file without any parent merging.

#### Input Parameters

| Parameter | Type | Required | Default | Description | Validation Rules |
|-----------|------|----------|---------|-------------|------------------|
| `operation` | String | Yes | - | Must be `"load_config"` | Exact match required |
| `registry_sheet_id` | String | Yes | - | Google Sheets ID of the registry | Must be valid sheet ID |
| `registry_sheet_name` | String | No | `"Config_Registry"` | Sheet tab name | Must exist in spreadsheet |
| `config_key` | String | Yes | - | Configuration key to load | Must exist in registry and be active |
| `parse_content` | Boolean | No | `true` | Parse JSON/YAML content | If false, return raw text |

#### Output Schema - Success

```json
{
  "success": true,
  "data": {
    "config_key": "llm_default",
    "content": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-5-20250929",
      "max_tokens": 8000,
      "temperature": 0.7
    },
    "content_type": "json",
    "is_parsed": true
  },
  "metadata": {
    "executionId": "exec_abc123",
    "durationMs": 320,
    "timestamp": "2026-01-14T10:30:00Z",
    "version": "2.0.0",
    "registry": {
      "sheet_id": "1abc...xyz",
      "sheet_name": "Config_Registry",
      "config_description": "Default LLM settings for all stages"
    },
    "source": {
      "file_location": "/Configuration/LLM/default.json",
      "file_id": "1def...ghi",
      "file_type": "json",
      "file_size_bytes": 245,
      "modified_at": "2026-01-12T14:00:00Z"
    }
  }
}
```

#### Output Fields Explanation

| Field | Type | Description |
|-------|------|-------------|
| `data.config_key` | String | The config key that was loaded |
| `data.content` | Object/String | Parsed content (object if JSON/YAML) or raw text |
| `data.content_type` | String | File type from registry |
| `data.is_parsed` | Boolean | Whether content was parsed (vs raw text) |
| `metadata.registry.*` | Object | Information about the registry source |
| `metadata.source.*` | Object | Information about the configuration file |

---

### 6.2 Operation: `load_with_hierarchy`

Loads a configuration and automatically merges it with all parent configurations in the hierarchy.

#### Input Parameters

| Parameter | Type | Required | Default | Description | Validation Rules |
|-----------|------|----------|---------|-------------|------------------|
| `operation` | String | Yes | - | Must be `"load_with_hierarchy"` | Exact match required |
| `registry_sheet_id` | String | Yes | - | Google Sheets ID of the registry | Must be valid sheet ID |
| `registry_sheet_name` | String | No | `"Config_Registry"` | Sheet tab name | Must exist in spreadsheet |
| `config_key` | String | Yes | - | Configuration key to load | Must exist in registry and be active |
| `max_depth` | Integer | No | `10` | Maximum parent chain depth | Prevents infinite loops |

#### Output Schema - Success

```json
{
  "success": true,
  "data": {
    "config_key": "llm_series_tl_content",
    "merged_content": {
      "provider": "anthropic",
      "model": "claude-opus-4-1-20250514",
      "max_tokens": 12000,
      "temperature": 0.8,
      "top_p": 0.9
    },
    "hierarchy": [
      {
        "config_key": "llm_default",
        "merge_strategy": null,
        "applied": true
      },
      {
        "config_key": "llm_stage_content",
        "merge_strategy": "merge_deep",
        "applied": true
      },
      {
        "config_key": "llm_series_tl_content",
        "merge_strategy": "merge_deep",
        "applied": true
      }
    ],
    "hierarchy_depth": 3
  },
  "metadata": {
    "executionId": "exec_abc124",
    "durationMs": 850,
    "timestamp": "2026-01-14T10:30:01Z",
    "version": "2.0.0",
    "configs_loaded": 3,
    "source_files": [
      "/Configuration/LLM/default.json",
      "/Configuration/LLM/stage_content.json",
      "/Configuration/LLM/series_tl_content.json"
    ]
  }
}
```

#### Hierarchy Loading Process

1. Load the requested config from registry
2. If it has a `parent_config_key`, recursively load parent
3. Continue until reaching a config with no parent (root)
4. Apply merge strategies from root → child
5. Return final merged configuration

#### Example Hierarchy

```
llm_default (root)
    ↓ [merge_deep]
llm_stage_content
    ↓ [merge_deep]
llm_series_tl_content (requested)
```

Result: `llm_default` merged with `llm_stage_content` merged with `llm_series_tl_content`

---

### 6.3 Operation: `list_configs`

Lists available configurations from the registry, optionally filtered by tags or other criteria.

#### Input Parameters

| Parameter | Type | Required | Default | Description | Validation Rules |
|-----------|------|----------|---------|-------------|------------------|
| `operation` | String | Yes | - | Must be `"list_configs"` | Exact match required |
| `registry_sheet_id` | String | Yes | - | Google Sheets ID of the registry | Must be valid sheet ID |
| `registry_sheet_name` | String | No | `"Config_Registry"` | Sheet tab name | Must exist in spreadsheet |
| `filter_tags` | Array | No | `[]` | Filter by tags (matches if ANY tag matches) | Array of strings |
| `filter_active_only` | Boolean | No | `true` | Only return active configs | - |
| `filter_file_type` | String | No | `null` | Filter by file type | E.g., `"json"`, `"markdown"` |

#### Output Schema - Success

```json
{
  "success": true,
  "data": {
    "total_count": 15,
    "filtered_count": 5,
    "configs": [
      {
        "config_key": "llm_default",
        "description": "Default LLM settings for all stages",
        "file_type": "json",
        "has_parent": false,
        "tags": ["llm", "default"],
        "is_active": true
      },
      {
        "config_key": "llm_stage_outline",
        "description": "LLM config for outline stage",
        "file_type": "json",
        "has_parent": true,
        "parent_config_key": "llm_default",
        "tags": ["llm", "stage", "outline"],
        "is_active": true
      }
    ]
  },
  "metadata": {
    "executionId": "exec_abc125",
    "durationMs": 180,
    "timestamp": "2026-01-14T10:30:02Z",
    "version": "2.0.0",
    "filters_applied": {
      "tags": ["llm"],
      "active_only": true,
      "file_type": null
    }
  }
}
```

---

### 6.4 Operation: `get_metadata`

Retrieves registry metadata for a configuration without loading the actual file content.

#### Input Parameters

| Parameter | Type | Required | Default | Description | Validation Rules |
|-----------|------|----------|---------|-------------|------------------|
| `operation` | String | Yes | - | Must be `"get_metadata"` | Exact match required |
| `registry_sheet_id` | String | Yes | - | Google Sheets ID of the registry | Must be valid sheet ID |
| `registry_sheet_name` | String | No | `"Config_Registry"` | Sheet tab name | Must exist in spreadsheet |
| `config_key` | String | Yes | - | Configuration key | Must exist in registry |

#### Output Schema - Success

```json
{
  "success": true,
  "data": {
    "config_key": "sanitization_sfa",
    "description": "SFA-specific sanitization rules",
    "file_location": "/Configuration/Sanitization/SFA.json",
    "file_type": "json",
    "parent_config_key": "sanitization_global",
    "merge_strategy": "merge_arrays",
    "is_active": true,
    "tags": ["sanitization", "sfa"],
    "created_date": "2026-01-10",
    "updated_date": "2026-01-14",
    "notes": "Extends global rules with SFA-specific vocabulary"
  },
  "metadata": {
    "executionId": "exec_abc126",
    "durationMs": 95,
    "timestamp": "2026-01-14T10:30:03Z",
    "version": "2.0.0"
  }
}
```

---

## 7. Error Handling

### 7.1 Error Codes

| Error Code | Description | When It Occurs | Recovery Action |
|------------|-------------|----------------|-----------------|
| `REGISTRY_NOT_FOUND` | Registry sheet does not exist | Invalid sheet ID or sheet name | Verify registry sheet ID and name |
| `REGISTRY_INVALID_SCHEMA` | Registry sheet missing required columns | Column headers don't match spec | Fix registry sheet structure |
| `CONFIG_KEY_NOT_FOUND` | Config key does not exist in registry | No matching config_key in registry | Check registry for available keys |
| `CONFIG_INACTIVE` | Configuration is marked inactive | `is_active` = FALSE in registry | Set config to active or use different config |
| `FILE_NOT_FOUND` | Configuration file not found in Drive | `file_location` path is invalid | Verify file exists at specified path |
| `FILE_READ_ERROR` | Error reading file from Google Drive | Drive API error during read | Check permissions and retry |
| `PARSE_ERROR` | Cannot parse file content | Invalid JSON/YAML syntax | Fix syntax in configuration file |
| `CIRCULAR_DEPENDENCY` | Parent chain creates circular reference | Parent references child in chain | Fix parent relationships in registry |
| `MAX_DEPTH_EXCEEDED` | Hierarchy exceeds max depth | Parent chain > max_depth parameter | Reduce hierarchy depth or increase max_depth |
| `PARENT_NOT_FOUND` | Parent config key does not exist | `parent_config_key` not in registry | Add parent config or remove reference |
| `INVALID_MERGE_STRATEGY` | Unknown merge strategy | Strategy not in allowed list | Use valid merge strategy |
| `MERGE_FAILED` | Cannot merge configurations | Incompatible structures or types | Review configurations for compatibility |
| `MISSING_PARAMETER` | Required parameter not provided | Required input missing | Provide all required parameters |
| `PERMISSION_DENIED` | Cannot access registry or files | Insufficient permissions | Check Google Drive/Sheets permissions |

### 7.2 Error Response Format

```json
{
  "success": false,
  "error": {
    "errorCode": "CONFIG_KEY_NOT_FOUND",
    "errorMessage": "The configuration key 'invalid_key' was not found in the registry",
    "errorDetails": {
      "operation": "load_config",
      "config_key": "invalid_key",
      "registry_sheet_id": "1abc...xyz",
      "registry_sheet_name": "Config_Registry",
      "total_configs_in_registry": 25,
      "suggestion": "Use 'list_configs' operation to see available configurations"
    }
  },
  "metadata": {
    "executionId": "exec_abc127",
    "durationMs": 120,
    "timestamp": "2026-01-14T10:30:04Z",
    "version": "2.0.0"
  }
}
```

---

## 8. Merge Strategies

### 8.1 Supported Strategies

| Strategy | Description | Use Case | Behavior |
|----------|-------------|----------|----------|
| `override` | Child completely replaces parent | Complete replacement needed | Parent discarded, child used as-is |
| `merge_deep` | Deep merge objects, child overrides on conflict | Hierarchical configs with overrides | Recursively merge; child values win |
| `merge_arrays` | Concatenate arrays, deduplicate primitives | Lists that should combine | Arrays concatenated, primitives deduped |
| `concat` | Simple concatenation (strings or arrays) | Text templates, lists | Direct concatenation without dedup |
| `merge_shallow` | Merge only top-level keys | Simple key-value configs | First-level merge only |

### 8.2 Merge Strategy Details

#### `override` Strategy
```javascript
// Parent
{ "a": 1, "b": 2, "c": 3 }

// Child
{ "a": 10, "d": 4 }

// Result (child completely replaces parent)
{ "a": 10, "d": 4 }
```

#### `merge_deep` Strategy
```javascript
// Parent
{
  "provider": "anthropic",
  "model": "claude-sonnet-4",
  "settings": {
    "temperature": 0.7,
    "max_tokens": 4000
  }
}

// Child
{
  "model": "claude-opus-4",
  "settings": {
    "temperature": 0.9,
    "top_p": 0.95
  }
}

// Result (deep merge, child wins on conflicts)
{
  "provider": "anthropic",
  "model": "claude-opus-4",
  "settings": {
    "temperature": 0.9,
    "max_tokens": 4000,
    "top_p": 0.95
  }
}
```

#### `merge_arrays` Strategy
```javascript
// Parent
{
  "vocabulary": ["delve", "tapestry"],
  "rules": ["rule1", "rule2"]
}

// Child
{
  "vocabulary": ["beacon", "delve"],
  "new_rules": ["rule3"]
}

// Result (arrays concatenated and deduped)
{
  "vocabulary": ["delve", "tapestry", "beacon"],
  "rules": ["rule1", "rule2"],
  "new_rules": ["rule3"]
}
```

#### `concat` Strategy
```javascript
// Parent (markdown template)
"# Introduction\n\nGlobal instructions..."

// Child
"\n\n# Series-Specific\n\nSFA requirements..."

// Result (simple concatenation)
"# Introduction\n\nGlobal instructions...\n\n# Series-Specific\n\nSFA requirements..."
```

#### `merge_shallow` Strategy
```javascript
// Parent
{
  "a": { "x": 1, "y": 2 },
  "b": 10
}

// Child
{
  "a": { "z": 3 },
  "c": 20
}

// Result (only top-level merge)
{
  "a": { "z": 3 },  // Child's "a" completely replaces parent's "a"
  "b": 10,
  "c": 20
}
```

### 8.3 Default Merge Strategy

If `merge_strategy` is not specified in the registry:
- For JSON/YAML files: Use `merge_deep`
- For text/markdown files: Use `concat`

---

## 9. Design by Contract

### 9.1 Contract Specification

```javascript
/**
 * @subflow CONFIG_LOADER
 * @version 2.0.0
 * @description Generic configuration loader using Google Sheets registry
 * 
 * @precondition Google Sheets OAuth credentials are configured and valid
 * @precondition Google Drive OAuth credentials are configured and valid
 * @precondition Registry sheet exists and is accessible
 * @precondition Registry sheet has required columns (config_key, file_location, file_type)
 * @precondition Registry sheet has no circular parent dependencies
 * @precondition Input parameters conform to operation requirements
 * 
 * @postcondition Returns configuration content in parsed or raw format
 * @postcondition For hierarchy operations, all parents are loaded and merged correctly
 * @postcondition Merge strategies are applied in correct order (root → leaf)
 * @postcondition Response follows standard success/error format
 * @postcondition Metadata includes source file paths and registry information
 * 
 * @invariant Registry sheet is never modified by the subflow
 * @invariant Configuration files are never modified by the subflow
 * @invariant Each operation is independent and stateless
 * @invariant Execution metadata is always recorded
 */
```

### 9.2 Preconditions

1. Google Sheets and Drive API credentials are authenticated
2. `registry_sheet_id` parameter points to a valid, accessible Google Sheet
3. Registry sheet contains required columns: `config_key`, `file_location`, `file_type`
4. Registry sheet has at least one active configuration
5. No circular dependencies in parent relationships
6. Configuration files referenced in registry exist in Google Drive
7. JSON/YAML files have valid syntax

### 9.3 Postconditions

1. Configuration content is returned in `data.content` or `data.merged_content`
2. For hierarchical loads, entire parent chain is loaded and merged
3. Merge strategies are applied correctly based on registry metadata
4. Response includes metadata about sources and execution
5. For list operations, all active configs matching filters are returned
6. Errors are caught and returned in standard format

### 9.4 Invariants

1. Registry sheet is read-only and never modified
2. Configuration files are read-only and never modified
3. Operations are stateless (no data persists between calls)
4. No caching occurs (each call reads fresh from Drive/Sheets)

---

## 10. Test Requirements

### 10.1 Unit Tests

| Test ID | Test Name | Input | Expected Output | Pass Criteria |
|---------|-----------|-------|-----------------|---------------|
| CL-U01 | Load simple config | `config_key: "llm_default"` | Parsed JSON content | Returns config without hierarchy |
| CL-U02 | Load config with parent | `config_key: "llm_stage_outline"` (has parent) | Single config only, no merge | Returns only requested config |
| CL-U03 | Load with hierarchy - 2 levels | `config_key: "llm_stage_outline"` with hierarchy | Merged parent + child | Correct 2-level merge |
| CL-U04 | Load with hierarchy - 3 levels | `config_key: "llm_series_tl_content"` | Merged 3-level hierarchy | Correct 3-level merge |
| CL-U05 | List all configs | No filters | All active configs | Returns all where is_active=TRUE |
| CL-U06 | List filtered by tags | `filter_tags: ["llm"]` | Only LLM configs | Only configs with "llm" tag |
| CL-U07 | List filtered by file type | `filter_file_type: "json"` | Only JSON configs | Only JSON file types |
| CL-U08 | Get metadata only | `config_key: "series_sfa"` | Registry metadata | No file content loaded |
| CL-U09 | Load markdown template | `config_key: "prompt_sfa_outline"` | Raw markdown text | Text returned unparsed |
| CL-U10 | Load with parse disabled | `parse_content: false` | Raw JSON text | JSON not parsed |
| CL-U11 | Merge strategy: override | Parent + child with override | Child replaces parent | Override works correctly |
| CL-U12 | Merge strategy: merge_deep | Parent + child with deep merge | Nested merge correct | Deep merge works |
| CL-U13 | Merge strategy: merge_arrays | Configs with arrays | Arrays concatenated | Array merge works |
| CL-U14 | Merge strategy: concat | Text configs | Text concatenated | Concat works |

### 10.2 Error Handling Tests

| Test ID | Test Name | Input | Expected Output | Pass Criteria |
|---------|-----------|-------|-----------------|---------------|
| CL-E01 | Invalid registry sheet ID | Bad sheet ID | `REGISTRY_NOT_FOUND` | Proper error code |
| CL-E02 | Invalid sheet name | Wrong sheet name | `REGISTRY_NOT_FOUND` | Proper error code |
| CL-E03 | Missing required column | Registry without config_key column | `REGISTRY_INVALID_SCHEMA` | Schema validation works |
| CL-E04 | Config key not found | Non-existent key | `CONFIG_KEY_NOT_FOUND` | Proper error code |
| CL-E05 | Inactive config | `is_active: FALSE` | `CONFIG_INACTIVE` | Respects active flag |
| CL-E06 | File not found | Invalid file_location | `FILE_NOT_FOUND` | Handles missing files |
| CL-E07 | Invalid JSON syntax | Malformed JSON file | `PARSE_ERROR` | Parse errors handled |
| CL-E08 | Circular dependency | A→B→C→A | `CIRCULAR_DEPENDENCY` | Detects circles |
| CL-E09 | Max depth exceeded | Chain > 10 levels | `MAX_DEPTH_EXCEEDED` | Depth limit enforced |
| CL-E10 | Parent not found | Parent key doesn't exist | `PARENT_NOT_FOUND` | Validates parents |
| CL-E11 | Invalid merge strategy | Unknown strategy | `INVALID_MERGE_STRATEGY` | Strategy validation |
| CL-E12 | Missing parameter | No config_key provided | `MISSING_PARAMETER` | Parameter validation |

### 10.3 Integration Tests

| Test ID | Test Name | Description | Pass Criteria |
|---------|-----------|-------------|---------------|
| CL-I01 | Real registry access | Load from actual registry sheet | Successfully reads registry |
| CL-I02 | Real file access | Load actual config from Drive | Successfully reads files |
| CL-I03 | Complete hierarchy | Load real 3-level hierarchy | Correct merge result |
| CL-I04 | Multiple file types | Load JSON, markdown, text | All types handled |
| CL-I05 | Large registry | Registry with 50+ configs | List operation works |
| CL-I06 | Tag filtering | Filter real configs by tags | Correct filtering |
| CL-I07 | Permission test | Access shared registry/files | Permissions work |

### 10.4 Performance Tests

| Test ID | Test Name | Target | Pass Criteria |
|---------|-----------|--------|---------------|
| CL-P01 | Single config load | < 500ms | Loads within 500ms |
| CL-P02 | Hierarchy load (3 levels) | < 1200ms | Loads and merges within 1.2s |
| CL-P03 | List all configs | < 800ms | Lists 50+ configs within 800ms |

---

## 11. Implementation Notes

### 11.1 Node Usage

**Google Sheets Nodes:**
- Read registry sheet
- Parse registry rows

**Google Drive Nodes:**
- Read configuration files by path
- Resolve folder IDs from paths

**Code Nodes:**
- Parse JSON/YAML content
- Implement merge strategies
- Detect circular dependencies
- Validate registry schema

**Control Flow Nodes:**
- If/Switch for operation routing
- Loop for hierarchy traversal

### 11.2 Registry Loading Algorithm

```javascript
function loadRegistry(sheetId, sheetName) {
  // 1. Read all rows from sheet
  const rows = await googleSheets.read(sheetId, sheetName);
  
  // 2. Validate schema
  const requiredColumns = ['config_key', 'file_location', 'file_type'];
  validateSchema(rows[0], requiredColumns);
  
  // 3. Build registry map
  const registry = {};
  for (let i = 1; i < rows.length; i++) {
    const row = parseRow(rows[i]);
    if (row.is_active !== false) {  // Include if TRUE or empty
      registry[row.config_key] = row;
    }
  }
  
  // 4. Validate no circular dependencies
  validateNoCircularDeps(registry);
  
  return registry;
}
```

### 11.3 Hierarchy Loading Algorithm

```javascript
function loadHierarchy(registry, configKey, maxDepth = 10) {
  const chain = [];
  let current = configKey;
  let depth = 0;
  
  // Build parent chain from child → root
  while (current && depth < maxDepth) {
    const config = registry[current];
    if (!config) {
      throw new Error(`PARENT_NOT_FOUND: ${current}`);
    }
    
    chain.unshift({  // Add to beginning
      config_key: current,
      file_id: config.file_location,  // file_location contains Google Drive file ID
      file_type: config.file_type,
      merge_strategy: config.merge_strategy
    });
    
    current = config.parent_config_key;
    depth++;
  }
  
  if (depth >= maxDepth && current) {
    throw new Error('MAX_DEPTH_EXCEEDED');
  }
  
  // Load and merge from root → leaf
  let merged = null;
  for (const item of chain) {
    const content = await loadFileById(item.file_id, item.file_type);
    
    if (merged === null) {
      merged = content;  // First (root) config
    } else {
      merged = applyMergeStrategy(merged, content, item.merge_strategy);
    }
  }
  
  return { merged, chain };
}
```

### 11.4 Merge Strategy Implementation

```javascript
function applyMergeStrategy(parent, child, strategy) {
  strategy = strategy || getDefaultStrategy(typeof child);
  
  switch (strategy) {
    case 'override':
      return child;
      
    case 'merge_deep':
      return mergeDeep(parent, child);
      
    case 'merge_arrays':
      return mergeArrays(parent, child);
      
    case 'concat':
      if (typeof parent === 'string') {
        return parent + child;
      }
      if (Array.isArray(parent)) {
        return [...parent, ...child];
      }
      throw new Error('MERGE_FAILED: concat requires string or array');
      
    case 'merge_shallow':
      return { ...parent, ...child };
      
    default:
      throw new Error(`INVALID_MERGE_STRATEGY: ${strategy}`);
  }
}

function mergeDeep(target, source) {
  const output = { ...target };
  
  for (const key in source) {
    if (source[key] instanceof Object && key in target) {
      output[key] = mergeDeep(target[key], source[key]);
    } else {
      output[key] = source[key];
    }
  }
  
  return output;
}

function mergeArrays(target, source) {
  const output = { ...target };
  
  for (const key in source) {
    if (Array.isArray(source[key]) && Array.isArray(target[key])) {
      output[key] = [...new Set([...target[key], ...source[key]])];
    } else {
      output[key] = source[key];
    }
  }
  
  return output;
}
```

### 11.5 Circular Dependency Detection

```javascript
function validateNoCircularDeps(registry) {
  const visited = new Set();
  
  for (const key in registry) {
    const path = new Set();
    let current = key;
    
    while (current) {
      if (path.has(current)) {
        throw new Error(`CIRCULAR_DEPENDENCY: ${Array.from(path).join(' → ')} → ${current}`);
      }
      
      path.add(current);
      visited.add(current);
      current = registry[current]?.parent_config_key;
    }
  }
}
```

### 11.6 File ID Resolution

Configuration files are identified using Google Drive file IDs stored directly in the `file_location` column.

**Key Benefits:**
1. **Location Independence**: Files can be moved or renamed without breaking references
2. **No Path Ambiguity**: Each file ID uniquely identifies exactly one file
3. **Simplified Resolution**: No need to traverse folder structures or resolve relative paths
4. **Works Across Drives**: File IDs work for files in My Drive, Shared Drives, or Shared with Me

**Implementation:**

```javascript
async function loadFileById(fileId, fileType) {
  try {
    // Fetch file content directly using Google Drive API
    const response = await drive.files.get({
      fileId: fileId,
      alt: 'media'
    });
    
    const content = response.data;
    
    // Parse based on file_type
    return parseContent(content, fileType);
    
  } catch (error) {
    if (error.code === 404) {
      throw new Error(`FILE_NOT_FOUND: ${fileId}`);
    }
    if (error.code === 403) {
      throw new Error(`ACCESS_DENIED: ${fileId}`);
    }
    throw error;
  }
}
```

**Error Handling:**
- `404 Not Found`: File ID doesn't exist or was deleted
- `403 Forbidden`: Service account lacks permission to access the file
- File IDs are validated as non-empty strings before API calls

---

## 12. Success Criteria

### 12.1 Functional Requirements ✓

- [ ] All four operations implemented (load_config, load_with_hierarchy, list_configs, get_metadata)
- [ ] Registry sheet is loaded and validated correctly
- [ ] Configuration files are loaded from Google Drive
- [ ] JSON/YAML parsing works correctly
- [ ] All merge strategies implemented and working
- [ ] Hierarchy loading works for 1-10 levels deep
- [ ] Circular dependency detection works
- [ ] Tag filtering works in list operation
- [ ] Inactive configs are excluded (unless specifically requested)

### 12.2 Error Handling Requirements ✓

- [ ] All 14 error codes implemented
- [ ] Error responses follow standard format
- [ ] Registry validation detects schema issues
- [ ] File not found errors handled gracefully
- [ ] Parse errors include helpful details
- [ ] Circular dependencies detected before loading

### 12.3 Testing Requirements ✓

- [ ] All 14 unit tests pass
- [ ] All 12 error handling tests pass
- [ ] All 7 integration tests pass
- [ ] All 3 performance tests meet targets

### 12.4 Documentation Requirements ✓

- [ ] README.md created with registry schema
- [ ] Contract specification documented
- [ ] All operations documented with examples
- [ ] Merge strategies explained with examples
- [ ] Error codes documented with recovery actions

### 12.5 Deployment Requirements ✓

- [ ] Workflow exported to `/workflows/config-loader/workflow.json`
- [ ] No credentials in exported JSON
- [ ] Version 2.0.0 set in workflow and metadata
- [ ] Example registry sheet created and shared
- [ ] Documentation includes registry setup instructions

---

## Appendix A: Example Registry Sheet Setup

### A.1 Creating the Registry

1. Create a new Google Sheet
2. Name the first tab "Config_Registry"
3. Add the following header row:

```
config_key | description | file_location | file_type | parent_config_key | merge_strategy | is_active | tags | created_date | updated_date | notes
```

4. Add configuration entries following the schema
5. Share the sheet with the service account
6. Copy the sheet ID from the URL

### A.2 Minimal Registry Example

For a simple content pipeline, you might have:

```
config_key           | description              | file_location                              | file_type | parent_config_key | merge_strategy | is_active
-------------------- | ------------------------ | ------------------------------------------ | --------- | ----------------- | -------------- | ---------
global_settings      | Global pipeline settings | 1a2b3c4d5e6f7g8h9i0j                       | json      |                   |                | TRUE
stage1_settings      | Stage 1 configuration    | 2b3c4d5e6f7g8h9i0j1k                       | json      | global_settings   | merge_deep     | TRUE
stage2_settings      | Stage 2 configuration    | 3c4d5e6f7g8h9i0j1k2l                       | json      | global_settings   | merge_deep     | TRUE
prompt_template      | Main prompt template     | 4d5e6f7g8h9i0j1k2l3m                       | markdown  |                   |                | TRUE
```

---

*End of CONFIG_LOADER Requirements Document v2.0*
