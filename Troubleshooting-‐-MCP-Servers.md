# Node.js Configuration for Salesforce DX MCP Server


Agentforce for Developers automatically configures the Salesforce DX MCP server. During setup, Agentforce for Developers attempts to locate a `Node.js` executable that is version 20 or later. If it cannot find a compatible version, Agentforce for Developers issues an error.

## Install Node.js for MCP Servers

1. Download and install Node.js version 20 or newer from the official [Node.js](https://nodejs.org/en/download) website using the OS installer.
2. Verify the installation by running the command in the terminal
   - `node --version` Example output:
```
 % node --version
v20.19.0
```
  - Optionally, you can also verify `npx -y @salesforce/mcp@latest --version`. Eventually the command should output the version of the MCP server and the version of Node.js. Example output: 
   ```
   [stdout-intercepted] @salesforce/mcp/0.21.4 darwin-arm64 node-v20.18.0
   ```
3. Open the Dev Agent MCP Servers view in Agentforce for Developers.
4. Click Configure MCP Servers.
5. In the `a4d_mcp_settings.json` file that opens, update the command with the full path to your npx executable.
6. Any third-party server installed from the Marketplace e.g. requiring Node.js (`"command": "npx"` in MCP JSON config) would also require installing Node.js as described above.      

### Example path formats

**macOS/Linux**: `/Users/myusername/.nvm/versions/node/v20.18.0/bin/npx`

**Windows**: `C:\Progra~1\nodejs\npx.cmd`


## Configuration Example

**macOS/Linux**:
```
...
    "https://github.com/salesforcecli/mcp": {
      "disabled": false,
      "timeout": 600,
      "type": "stdio",
      "command": "/Users/myusername/.nvm/versions/node/v20.18.0/bin/npx",
      "args": [
        "-y",
        "@salesforce/mcp@latest",
        "--orgs",
        "ALLOW_ALL_ORGS",
        "--tools",
        "get_username,deploy_metadata,retrieve_metadata,run_apex_test,run_soql_query,guide_lwc_development,orchestrate_lwc_component_creation,guide_lwc_accessibility,create_lwc_component,assign_permission_set,list_all_orgs,list_devops_center_projects,list_devops_center_work_items,create_devops_center_pull_request,promote_devops_center_work_item,commit_devops_center_work_item,check_devops_center_commit_status,checkout_devops_center_work_item,run_code_analyzer,describe_code_analyzer_rule,detect_devops_center_merge_conflict,resolve_devops_center_merge_conflict"
      ]
    }
...
```

**Windows**:
```
...
    "https://github.com/salesforcecli/mcp": {
      "disabled": false,
      "timeout": 600,
      "type": "stdio",
      "command": "cmd",
      "args": [
        "/c",
        "C:\\Progra~1\\nodejs\\npx.cmd",
        "-y",
        "@salesforce/mcp@latest",
        "--orgs",
        "ALLOW_ALL_ORGS",
        "--tools",
        "get_username,deploy_metadata,retrieve_metadata,run_apex_test,run_soql_query,guide_lwc_development,orchestrate_lwc_component_creation,guide_lwc_accessibility,create_lwc_component,assign_permission_set,list_all_orgs,list_devops_center_projects,list_devops_center_work_items,create_devops_center_pull_request,promote_devops_center_work_item,commit_devops_center_work_item,check_devops_center_commit_status,checkout_devops_center_work_item,run_code_analyzer,describe_code_analyzer_rule,detect_devops_center_merge_conflict,resolve_devops_center_merge_conflict"
      ]
    }
...
``` 

## Reset Salesforce DX MCP Server
Custom edits to the DX server configuration may lead to unexpected behavior or errors. To restore the default configuration, follow these steps:

- In the "MCP Servers" view, under the "Installed" tab, locate the "Salesforce DX" server.
- Toggle off the "Salesforce DX" server to disable it first.
- Click the server entry to expand its details.
- Click "Delete Server" to remove it.
- Restart VS Code (or Reload by pressing `Ctrl/Cmd+Shift+P` → `Developer: Reload Window`).
- Confirm the DX server configurations have been reset to their default values in the `a4d_mcp_settings.json` file. 
<img width="686" height="648" alt="image" src="https://github.com/user-attachments/assets/752915e1-79c4-4499-bfc3-f1906ceadb04" />


Note: Only the Salesforce DX MCP server config would be restored to its default value on restart. Any other server configs would be preserved as is.