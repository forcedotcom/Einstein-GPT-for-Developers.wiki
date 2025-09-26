Agentforce for Developers automatically configures the Salesforce DX MCP server. While doing so, Agentforce for Developers attempts to find a Node.js executable that is v20 or later. If it cannot, Agentforce for Developers will issue an error and simply put "node" or "npx" in the `command` property. 

To get things working, download and install [Node.js](https://nodejs.org/en/download) v20 or newer. Open the Dev Agent MCP Servers view in Agentforce for Developers and click "Configure MCP Servers". In the `a4d_mcp_settings.json` file that opens, place the path to your node executable (eg. `/Users/myusername/.nvm/versions/node/v20.18.0/bin/node`) in the `command` property of the `https://github.com/salesforcecli/mcp` configuration.

For example:
```
...
    "https://github.com/salesforcecli/mcp": {
      "disabled": false,
      "timeout": 600,
      "type": "stdio",
      "command": "/Users/myusername/.nvm/versions/node/v20.18.0/bin/node",
      "args": [
        "/Users/myusername/Library/Application Support/Code/User/globalStorage/salesforce.salesforcedx-einstein-gpt/MCP/a4d-mcp-wrapper.js",
        "@salesforce/mcp@latest",
        "--orgs",
        "ALLOW_ALL_ORGS",
        "--tools",
        "get_username,deploy_metadata,retrieve_metadata,run_apex_test,run_soql_query,guide_lwc_development,orchestrate_lwc_component_creation,guide_lwc_accessibility,create_lwc_component,assign_permission_set,list_all_orgs,list_devops_center_projects,list_devops_center_work_items,create_devops_center_pull_request,promote_devops_center_work_item,commit_devops_center_work_item,check_devops_center_commit_status,checkout_devops_center_work_item,run_code_analyzer,describe_code_analyzer_rule,detect_devops_center_merge_conflict,resolve_devops_center_merge_conflict"
      ]
    }
...
```