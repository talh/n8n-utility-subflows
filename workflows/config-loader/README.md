# CONFIG_LOADER

## Overview

**Version**: 2.0.0
**Purpose**: Generic, metadata-driven configuration loader using a Google Sheets registry as the source of truth for configuration metadata.

The CONFIG_LOADER subflow provides a flexible, domain-independent way to manage configurations. Instead of hardcoding configuration paths and relationships, it uses a registry sheet that defines what configurations exist, where they're stored, and how they relate to each other.

### Key Features

- **Registry-Driven**: All configuration metadata stored in a single Google Sheet
- **Location Independent**: Files referenced by Google Drive file IDs (not paths)
- **Hierarchical Configurations**: Support for parent-child relationships with automatic merging
- **Five Merge Strategies**: `override`, `merge_deep`, `merge_arrays`, `concat`, `merge_shallow`
- **Zero Code Changes**: Add new configurations by updating the registry sheet

---

## Contract Specification

### Preconditions

- Google Sheets OAuth credentials are configured and valid
- Google Drive OAuth credentials are configured and valid
- Registry sheet exists and is accessible
- Registry sheet has required columns: `config_key`, `file_location`, `file_type`
- Registry sheet has no circular parent dependencies
- Input parameters conform to operation requirements

### Postconditions

- Returns configuration content in `data.content` or `data.merged_content`
- For hierarchy operations, all parents are loaded and merged correctly (root → leaf)
- Merge strategies are applied in correct order
- Response follows standard success/error format
- Metadata includes source file information and execution details

### Invariants

- Registry sheet is never modified by the subflow
- Configuration files are never modified by the subflow
- Each operation is independent and stateless
- No caching occurs (each call reads fresh from Drive/Sheets)
- Execution metadata is always recorded

---

## Operations

### load_config

Loads a single configuration file without any parent merging.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | Yes | - | Must be `"load_config"` |
| registry_sheet_id | String | Yes | - | Google Sheets ID of the registry |
| registry_sheet_name | String | No | `"Config_Registry"` | Sheet tab name |
| config_key | String | Yes | - | Configuration key to load |
| parse_content | Boolean | No | `true` | Parse JSON/YAML content |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "config_key": "llm_default",
    "content": {
      "provider": "anthropic",
      "model": "claude-sonnet-4-5-20250929",
      "max_tokens": 8000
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
      "config_description": "Default LLM settings"
    },
    "source": {
      "file_id": "1def...ghi",
      "file_type": "json"
    }
  }
}
```

---

### load_with_hierarchy

Loads a configuration and automatically merges it with all parent configurations in the hierarchy.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | Yes | - | Must be `"load_with_hierarchy"` |
| registry_sheet_id | String | Yes | - | Google Sheets ID of the registry |
| registry_sheet_name | String | No | `"Config_Registry"` | Sheet tab name |
| config_key | String | Yes | - | Configuration key to load |
| max_depth | Integer | No | `10` | Maximum parent chain depth |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "config_key": "llm_series_tl_content",
    "merged_content": {
      "provider": "anthropic",
      "model": "claude-opus-4-1-20250514",
      "max_tokens": 12000,
      "temperature": 0.8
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
    "source_files": ["file_id_1", "file_id_2", "file_id_3"]
  }
}
```

---

### list_configs

Lists available configurations from the registry, optionally filtered.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | Yes | - | Must be `"list_configs"` |
| registry_sheet_id | String | Yes | - | Google Sheets ID of the registry |
| registry_sheet_name | String | No | `"Config_Registry"` | Sheet tab name |
| filter_tags | Array | No | `[]` | Filter by tags (ANY match) |
| filter_active_only | Boolean | No | `true` | Only return active configs |
| filter_file_type | String | No | `null` | Filter by file type |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "total_count": 15,
    "filtered_count": 5,
    "configs": [
      {
        "config_key": "llm_default",
        "description": "Default LLM settings",
        "file_type": "json",
        "has_parent": false,
        "parent_config_key": null,
        "tags": ["llm", "default"],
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

### get_metadata

Retrieves registry metadata for a configuration without loading the actual file content.

**Input Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| operation | String | Yes | - | Must be `"get_metadata"` |
| registry_sheet_id | String | Yes | - | Google Sheets ID of the registry |
| registry_sheet_name | String | No | `"Config_Registry"` | Sheet tab name |
| config_key | String | Yes | - | Configuration key |

**Output Schema:**

```json
{
  "success": true,
  "data": {
    "config_key": "sanitization_sfa",
    "description": "SFA-specific sanitization rules",
    "file_location": "4d5e6f7g8h9i0j1k2l3m",
    "file_type": "json",
    "parent_config_key": "sanitization_global",
    "merge_strategy": "merge_arrays",
    "is_active": true,
    "tags": ["sanitization", "sfa"],
    "created_date": "2026-01-10",
    "updated_date": "2026-01-14",
    "notes": "Extends global rules"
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

## Error Codes

| Code | Description | Recovery Action |
|------|-------------|-----------------|
| `MISSING_PARAMETER` | Required parameter not provided | Provide all required parameters |
| `REGISTRY_NOT_FOUND` | Registry sheet does not exist | Verify registry sheet ID and name |
| `REGISTRY_INVALID_SCHEMA` | Registry missing required columns | Fix registry sheet structure |
| `CONFIG_KEY_NOT_FOUND` | Config key not in registry | Check registry for available keys |
| `CONFIG_INACTIVE` | Configuration marked inactive | Set config to active or use different config |
| `FILE_NOT_FOUND` | Configuration file not found | Verify file exists at file_location |
| `FILE_READ_ERROR` | Error reading file from Drive | Check permissions and retry |
| `PARSE_ERROR` | Cannot parse file content | Fix syntax in configuration file |
| `CIRCULAR_DEPENDENCY` | Parent chain creates circle | Fix parent relationships in registry |
| `MAX_DEPTH_EXCEEDED` | Hierarchy exceeds max depth | Reduce hierarchy depth or increase max_depth |
| `PARENT_NOT_FOUND` | Parent config key doesn't exist | Add parent config or remove reference |
| `INVALID_MERGE_STRATEGY` | Unknown merge strategy | Use valid merge strategy |
| `MERGE_FAILED` | Cannot merge configurations | Review configurations for compatibility |
| `PERMISSION_DENIED` | Cannot access registry or files | Check Google Drive/Sheets permissions |

---

## Merge Strategies

### override

Child completely replaces parent.

```javascript
// Parent: { "a": 1, "b": 2 }
// Child:  { "a": 10, "c": 3 }
// Result: { "a": 10, "c": 3 }
```

### merge_deep

Recursively merge objects; child values win on conflict.

```javascript
// Parent: { "settings": { "temp": 0.7, "tokens": 4000 } }
// Child:  { "settings": { "temp": 0.9, "top_p": 0.95 } }
// Result: { "settings": { "temp": 0.9, "tokens": 4000, "top_p": 0.95 } }
```

### merge_arrays

Concatenate arrays and deduplicate primitive values.

```javascript
// Parent: { "words": ["delve", "tapestry"] }
// Child:  { "words": ["beacon", "delve"] }
// Result: { "words": ["delve", "tapestry", "beacon"] }
```

### concat

Simple concatenation for strings or arrays.

```javascript
// Parent: "# Introduction\n\nGlobal rules..."
// Child:  "\n\n# Series Rules\n\nSFA specific..."
// Result: "# Introduction\n\nGlobal rules...\n\n# Series Rules\n\nSFA specific..."
```

### merge_shallow

Merge only top-level keys; nested objects are replaced.

```javascript
// Parent: { "a": { "x": 1 }, "b": 2 }
// Child:  { "a": { "y": 2 }, "c": 3 }
// Result: { "a": { "y": 2 }, "b": 2, "c": 3 }
```

### Default Strategy

If `merge_strategy` is not specified:
- JSON/YAML files: `merge_deep`
- Text/Markdown files: `concat`

---

## Usage Examples

### Example 1: Load a Simple Configuration

```json
// Input
{
  "operation": "load_config",
  "registry_sheet_id": "1abc2def3ghi4jkl5mno6pqr7stu8vwx",
  "config_key": "llm_default"
}

// Output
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
  "metadata": { ... }
}
```

### Example 2: Load Configuration with Hierarchy

```json
// Input
{
  "operation": "load_with_hierarchy",
  "registry_sheet_id": "1abc2def3ghi4jkl5mno6pqr7stu8vwx",
  "config_key": "llm_series_tl_content"
}

// Output (3-level hierarchy merged)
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
      { "config_key": "llm_default", "merge_strategy": null },
      { "config_key": "llm_stage_content", "merge_strategy": "merge_deep" },
      { "config_key": "llm_series_tl_content", "merge_strategy": "merge_deep" }
    ],
    "hierarchy_depth": 3
  },
  "metadata": { ... }
}
```

### Example 3: List Configurations by Tag

```json
// Input
{
  "operation": "list_configs",
  "registry_sheet_id": "1abc2def3ghi4jkl5mno6pqr7stu8vwx",
  "filter_tags": ["llm", "stage"]
}

// Output
{
  "success": true,
  "data": {
    "total_count": 25,
    "filtered_count": 8,
    "configs": [
      {
        "config_key": "llm_stage_outline",
        "description": "LLM config for outline stage",
        "file_type": "json",
        "has_parent": true,
        "tags": ["llm", "stage", "outline"]
      },
      ...
    ]
  },
  "metadata": { ... }
}
```

### Example 4: Get Metadata Without Loading File

```json
// Input
{
  "operation": "get_metadata",
  "registry_sheet_id": "1abc2def3ghi4jkl5mno6pqr7stu8vwx",
  "config_key": "prompt_sfa_outline"
}

// Output
{
  "success": true,
  "data": {
    "config_key": "prompt_sfa_outline",
    "description": "SFA outline generation prompt",
    "file_location": "8hij9klm0nop1qrs2tuv3wxy4zab5cde",
    "file_type": "markdown",
    "parent_config_key": null,
    "merge_strategy": null,
    "is_active": true,
    "tags": ["prompt", "sfa", "outline"]
  },
  "metadata": { ... }
}
```

---

## Dependencies

### Credentials Required

- **Google Sheets OAuth2 API**: For reading the configuration registry
- **Google Drive OAuth2 API**: For reading configuration files

### External Services

- Google Sheets API
- Google Drive API

### Other Subflows

None - CONFIG_LOADER is a foundational subflow with no dependencies on other subflows.

---

## Configuration Registry Setup

### Registry Sheet Structure

Create a Google Sheet with a tab named `Config_Registry` containing these columns:

| Column | Type | Required | Description |
|--------|------|----------|-------------|
| `config_key` | String | Yes | Unique identifier |
| `description` | String | No | Human-readable description |
| `file_location` | String | Yes | Google Drive file ID |
| `file_type` | String | Yes | `json`, `markdown`, `text`, `yaml` |
| `parent_config_key` | String | No | Parent config for inheritance |
| `merge_strategy` | String | No | How to merge with parent |
| `is_active` | Boolean | No | TRUE/FALSE (default: TRUE) |
| `tags` | String | No | Comma-separated tags |
| `created_date` | Date | No | When config was added |
| `updated_date` | Date | No | Last update date |
| `notes` | String | No | Additional notes |

### Example Registry

| config_key | description | file_location | file_type | parent_config_key | merge_strategy | is_active | tags |
|------------|-------------|---------------|-----------|-------------------|----------------|-----------|------|
| llm_default | Default LLM settings | 1abc2def3ghi | json | | | TRUE | llm,default |
| llm_stage_outline | Outline stage LLM | 2bcd3efg4hij | json | llm_default | merge_deep | TRUE | llm,stage |
| prompt_global | Global prompt template | 3cde4fgh5ijk | markdown | | | TRUE | prompt |

### Getting File IDs

To get a Google Drive file ID:
1. Right-click the file in Google Drive
2. Select "Get link"
3. The ID is the string between `/d/` and `/view` in the URL

Example: `https://drive.google.com/file/d/1abc2def3ghi4jkl5mno/view` → ID is `1abc2def3ghi4jkl5mno`

---

## Testing

### Unit Tests

- Load simple config (no parent)
- Load config that has parent (single file only)
- Load with hierarchy - 2 and 3 levels
- List all configs with various filters
- Get metadata without loading file
- Test all five merge strategies
- Load markdown/text templates

### Error Handling Tests

- Invalid registry sheet ID → `REGISTRY_NOT_FOUND`
- Missing required columns → `REGISTRY_INVALID_SCHEMA`
- Non-existent config key → `CONFIG_KEY_NOT_FOUND`
- Inactive config → `CONFIG_INACTIVE`
- Missing file → `FILE_NOT_FOUND`
- Invalid JSON → `PARSE_ERROR`
- Circular dependencies → `CIRCULAR_DEPENDENCY`
- Deep hierarchy → `MAX_DEPTH_EXCEEDED`

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 2.0.0 | 2026-01-14 | Initial release with four operations, five merge strategies, and comprehensive error handling |

---

*End of README*
