## Platform-Hosted MCP Servers

Salesforce hosted Model Context Protocol (MCP) servers let Agentforce Vibes connect to remote Salesforce capabilities without relying only on local MCP services. In Agentforce Vibes, these hosted servers are configured by default so developers can start with out-of-the-box access. This simplifies onboarding and reduces manual setup for common MCP use cases.

Agentforce Vibes connects to Salesforce platform-hosted MCP servers using an org JWT for
authentication — no OAuth client credentials are required. If a Platform Hosted MCP server
fails to connect, use the guidance below to diagnose and fix the issue.

**Prerequisites:** Your org admin must activate the Platform Hosted MCP servers using the information [here](https://help.salesforce.com/s/articleView?language=en_US&id=platform.hosted_mcp_servers.htm&type=5)

**On this page:**
- [Server Not Enabled in Org Setup](#server-not-enabled-in-org-setup)


---

### Server Not Enabled in Org Setup

**Error message:** `The Salesforce platform MCP server '<name>' is not enabled for this org. An admin must enable it in Setup > Einstein Agent MCP Servers.`

The MCP server has not been activated in your org.

**Resolution:**
1. Log in to your org as an admin.
2. Navigate to **Setup > Einstein > Agent MCP Servers**.
3. Find the server by name and toggle it **Enabled**.
4. In Agentforce Vibes, reconnect the MCP server.

See also: [Set Up Platform-Hosted MCP Servers](https://help.salesforce.com/s/articleView?id=platform.hosted_mcp_servers_setup.htm&type=5)

---
