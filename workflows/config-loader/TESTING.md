# Testing CONFIG_LOADER with TEST_CONFIG_LOADER Workflow

This guide explains how to run tests for the CONFIG_LOADER subflow using the TEST_CONFIG_LOADER workflow.

## Prerequisites

1. **n8n instance running** - Your self-hosted n8n must be accessible
2. **CONFIG_LOADER workflow imported and active** - The main workflow must be deployed first
3. **Google Sheets credentials configured** - OAuth credentials for Google Sheets must be set up in n8n
4. **Test Config Registry** - A Google Sheet with test configuration data

## Setup Steps

### Step 1: Import the Test Workflow

1. Open your n8n instance
2. Click **⋯** (menu) → **Import from File**
3. Select `workflows/config-loader/test-workflow.json`
4. The workflow "TEST_CONFIG_LOADER" will be imported

### Step 2: Configure the Test Workflow

Before running, you must configure two things:

#### A. Set Your Google Sheet ID

1. Open the **"Set Registry Config"** node
2. Replace `PASTE_YOUR_GOOGLE_SHEET_ID_HERE` with your actual Google Sheet ID
   - Find this in your sheet URL: `https://docs.google.com/spreadsheets/d/[SHEET_ID]/edit`
3. Verify `registry_sheet_name` matches your sheet tab name (default: `Config_Registry`)

#### B. Link Execute Workflow Nodes to CONFIG_LOADER

Each "Call:" node needs to reference the CONFIG_LOADER workflow:

1. Open each of these nodes:
   - Call: list_configs
   - Call: load_config
   - Call: load_with_hierarchy
   - Call: get_metadata
   - Call: error_missing
   - Call: error_not_found

2. In each node, set **Workflow** to select "CONFIG_LOADER" from the dropdown

### Step 3: Prepare Test Data

Ensure your Config Registry Google Sheet has test entries:

| config_key | description | file_type | ... |
|------------|-------------|-----------|-----|
| test_config | Test configuration | json | ... |
| test_child_config | Config with parent | json | ... |

## Running Tests

### Run a Single Test Case

1. Open the **"Set Registry Config"** node
2. Set `test_case` to one of:
   - `list_configs` - Tests listing all configurations
   - `load_config` - Tests loading a specific config
   - `load_with_hierarchy` - Tests loading config with parent inheritance
   - `get_metadata` - Tests retrieving config metadata only
   - `error_missing_param` - Tests missing parameter error handling
   - `error_config_not_found` - Tests config not found error handling

3. Click **Execute Workflow**
4. Check the result in the corresponding "Result:" node

### Expected Results

| Test Case | Expected Outcome |
|-----------|------------------|
| list_configs | `status: PASS` with count of configs found |
| load_config | `status: PASS` with loaded config data |
| load_with_hierarchy | `status: PASS` with hierarchy depth |
| get_metadata | `status: PASS` with file_type and metadata |
| error_missing_param | `status: PASS` (expects MISSING_PARAMETER error) |
| error_config_not_found | `status: PASS` (expects CONFIG_KEY_NOT_FOUND error) |

## Running All Tests

To run all test cases, you have two options:

### Option A: Manual Sequential Execution

Run the workflow 6 times, changing `test_case` each time:
1. Set `test_case` = `list_configs` → Execute → Note result
2. Set `test_case` = `load_config` → Execute → Note result
3. Set `test_case` = `load_with_hierarchy` → Execute → Note result
4. Set `test_case` = `get_metadata` → Execute → Note result
5. Set `test_case` = `error_missing_param` → Execute → Note result
6. Set `test_case` = `error_config_not_found` → Execute → Note result

### Option B: Using Claude Desktop with n8n MCP Server

If you have Claude Desktop connected to the n8n MCP server, you can ask Claude to run the tests:

```
Run the TEST_CONFIG_LOADER workflow with test_case set to "list_configs"
```

Claude can use the MCP tools to:
1. List workflows to find TEST_CONFIG_LOADER's ID
2. Execute the workflow with specific input data
3. Retrieve and interpret the execution results

#### MCP Commands Claude Can Use

| Action | MCP Tool |
|--------|----------|
| Find workflow ID | `list_workflows` or `search_workflows` |
| Execute workflow | `execute_workflow` with input data |
| Check execution | `get_execution` to retrieve results |

#### Example Prompt for Claude Desktop

```
Using the n8n MCP server:
1. Find the TEST_CONFIG_LOADER workflow
2. Execute it with this input:
   - registry_sheet_id: "your-sheet-id"
   - registry_sheet_name: "Config_Registry"
   - test_case: "list_configs"
3. Show me the test result
```

## Interpreting Results

Each test produces output with this structure:

```json
{
  "test_name": "list_configs",
  "status": "PASS",
  "details": "Found 5 of 10 configs",
  "response": { ... full response from CONFIG_LOADER ... }
}
```

### Status Values

| Status | Meaning |
|--------|---------|
| PASS | Test completed successfully with expected outcome |
| FAIL | Test failed - check `details` for reason |
| UNKNOWN | Unexpected response structure |

## Troubleshooting

### "Workflow not found" Error
- Ensure CONFIG_LOADER is imported and saved
- Re-select the workflow in each "Call:" node

### "Authentication failed" Error
- Check Google Sheets credentials in n8n
- Verify the credential is selected in CONFIG_LOADER's Google Sheets node

### "Sheet not found" Error
- Verify `registry_sheet_name` matches exactly (case-sensitive)
- Check the Google Sheet ID is correct

### Test Returns FAIL When It Should PASS
- Verify test data exists in your Config Registry
- Check `config_key` values match your test data
- For `load_with_hierarchy`, ensure the config has a `parent_key` set
