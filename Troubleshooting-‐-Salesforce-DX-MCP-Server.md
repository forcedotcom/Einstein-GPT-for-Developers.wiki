# Node.js Configuration for Salesforce DX MCP Server

👉 Pre-requisite: [Set Up Agentforce for Developers Extension | Agentforce for Developers Extension | Salesforce Developers](https://developer.salesforce.com/docs/platform/einstein-for-devs/guide/einstein-setup.html)

Agentforce for Developers ships pre-configured with the [Salesforce DX MCP server](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_mcp_use_core_tools.htm). During setup, Agentforce for Developers attempts to locate a Node.js executable that is version 20 or later. If it cannot find a compatible version, Agentforce for Developers issues an error.

## Install Node.js for MCP Servers

1. [Download and install Node.js](https://nodejs.org/en/download) version 20 or newer using the OS specific installer.
2. Verify the installation is in your system path and discoverable by the extension by running the command in the terminal
   
  - `node --version`
```
 % node --version
v20.19.0
```
  - If `node` is not in the system path, ensure you have installed it using the OS specific installer. 
  - If you are unable to install Node.js on your system, you can also install [Salesforce CLI](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_install_cli.htm) version v2.91.5 or higher using the official installer for Mac or Windows. Salesforce DX MCP server would be configured to run using the sf cli. 
3. Restart VSCode. Open the Dev Agent MCP Servers view in Agentforce for Developers.
4. Enable ["Salesforce DX" MCP server](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_mcp_use_core_tools.htm).

### Third-party MCP servers
- Any third-party server installed from the Marketplace e.g. requiring Node.js (e.g. `"command": "npx"` in MCP JSON config) would also require installing Node.js as described above.      
- If enabling a MCP server results in a `spawn .. ENOENT` error, it means that the required software that is mentioned in the `command` of the server config is not installed in your system or available in your system path. 

## Salesforce DX MCP server configuration example
```
...
"https://github.com/salesforcecli/mcp": {
      "disabled": true,
      "timeout": 600,
      "type": "stdio",
      "command": "node",
      "args": [
        "/Users/myusername/Library/Application Support/Code/User/globalStorage/salesforce.salesforcedx-einstein-gpt/MCP/a4d-mcp-wrapper.js",
        "@salesforce/mcp@latest",
        "--orgs",
        "ALLOW_ALL_ORGS",
        "--toolsets",
        "metadata",
        "--tools",
   "get_username,run_apex_test,run_soql_query,guide_lwc_development,orchestrate_lwc_component_creation,guide_lwc_accessibility,create_lwc_component_from_prd,assign_permission_set,list_all_orgs,list_devops_center_projects,list_devops_center_work_items,create_devops_center_pull_request,promote_devops_center_work_item,commit_devops_center_work_item,check_devops_center_commit_status,checkout_devops_center_work_item,run_code_analyzer,describe_code_analyzer_rule,detect_devops_center_merge_conflict,resolve_devops_center_merge_conflict"
      ]
    }
...
``` 

## Reset Salesforce DX MCP Server
Custom edits to the Salesforce DX MCP server configuration could lead to unexpected behaviour or errors. To restore the default configuration, follow these steps:

- In the "MCP Servers" view, under the "Installed" tab, locate the "Salesforce DX" server.
- Toggle off the "Salesforce DX" server to disable it first.
- Click the server entry to expand its details.
- Click "Delete Server" to remove it.
- Restart VS Code (or Reload by pressing `Ctrl/Cmd+Shift+P` → `Developer: Reload Window`).
- Confirm the DX server configurations have been reset to their default values in the `a4d_mcp_settings.json` file. 
<img width="686" height="648" alt="image" src="https://github.com/user-attachments/assets/752915e1-79c4-4499-bfc3-f1906ceadb04" />


Note: Only the Salesforce DX MCP server config would be restored to its default value on VSCode restart. Any other server configs would be preserved as is.