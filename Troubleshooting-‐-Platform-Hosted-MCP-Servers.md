## Platform-Hosted MCP Servers

Agentforce Vibes connects to Salesforce platform-hosted MCP servers using an org JWT for
authentication — no OAuth client credentials are required. If a platform-hosted MCP server
fails to connect, use the guidance below to diagnose and fix the issue.

**Prerequisites:** Your org admin must complete the platform-hosted MCP server setup described in
[Set Up Platform-Hosted MCP Servers](https://help.salesforce.com/s/articleView?id=platform.hosted_mcp_servers_setup.htm&type=5)
before servers can be used from Agentforce Vibes.

**On this page:**
- [Server Not Enabled in Org Setup](#server-not-enabled-in-org-setup)
- [Wrong URL for Org Type](#wrong-url-for-org-type)
- [Insufficient Token Scopes](#insufficient-token-scopes)
- [Access Denied](#access-denied)
- [Authentication Failure](#authentication-failure)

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

### Wrong URL for Org Type

**Error message:** `Salesforce platform MCP server not found (HTTP 404). Verify the server URL matches your org type (production vs sandbox/scratch org).`

Platform-hosted MCP server URLs differ by org type. Using a production URL against a sandbox
org (or vice versa) results in a 404.

**Resolution:** Update the `url` in your MCP server config (`a4d_mcp_settings.json`) to match
your connected org type, then reconnect. Refer to
[Set Up Platform-Hosted MCP Servers](https://help.salesforce.com/s/articleView?id=platform.hosted_mcp_servers_setup.htm&type=5)
for the correct URL for your org type.

---

### Insufficient Token Scopes

**Error message:** `The current token does not have the required scopes for platform MCP access (HTTP 403).`

The token used for authentication does not have the required OAuth scopes for platform MCP access.

**Resolution:** Refer to
[Set Up Platform-Hosted MCP Servers](https://help.salesforce.com/s/articleView?id=platform.hosted_mcp_servers_setup.htm&type=5)
for the required token configuration. This is a known limitation during the beta period.

---

### Access Denied

**Error message:** `Access denied to the Salesforce platform MCP server (HTTP 403). Ensure MCP is enabled for your org and you have the required permissions.`

MCP may not be enabled at the org level, or your user profile is missing the required
permission set.

**Resolution:**
1. Ask your admin to verify MCP is enabled by following the steps in
   [Set Up Platform-Hosted MCP Servers](https://help.salesforce.com/s/articleView?id=platform.hosted_mcp_servers_setup.htm&type=5).
2. Ensure your user has the **Agentforce MCP** permission set assigned.
3. Reconnect the MCP server in Agentforce Vibes.

---

### Authentication Failure

**Error message:** `Authentication failed for the Salesforce platform MCP server (HTTP 401). The JWT token may be expired or invalid. Try disconnecting and reconnecting to your org.`

The token used for authentication is no longer valid.

**Resolution:**
1. Run the **SF: Disconnect from Org** command.
2. Run the **SF: Connect to Org** command to re-authenticate.
3. Re-enable the MCP server — a fresh token will be obtained automatically.