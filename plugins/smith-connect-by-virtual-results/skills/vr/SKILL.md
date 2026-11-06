---
name: vr
description: Use Smith Connect by Virtual Results or VR to check my listings, look up an agent, show the roster, find testimonials, compare active listing prices/counts, or administer Smith app users. Triggers include Virtual Results MCP, VR roster, VR listing, VR listings, VR testimonials, Agent Inc, Smith agents, list everyone, add/remove a Smith member or administrator, send connection instructions, connect/sign in, missing connection, sign out, log out, switch account, and reset the Smith connection. Use connected brokerage tools before any web search.
---

# Smith Connect by Virtual Results

## Connect, sign in, sign out or repair a missing connection

Handle these requests before trying data tools. If the service is missing or authentication fails, give the following actionable route immediately; do not require get_smith_workflow to work first.

- **Connect / sign in:** Open Claude’s Customize → Connectors → Smith Connect by Virtual Results → Connect. If it is absent and custom connectors are allowed, select Add custom connector, name it Smith Connect by Virtual Results and enter `https://smith.virtualresultsplatform.com/mcp`. Choose Sign in now and Register automatically if offered, then follow the hosted VR Identity authorization. Each person needs approved Smith access; no API key is required. If organization policy blocks adding it, the organization owner must approve/distribute it first.
- **Sign out / switch account / reset a remembered login:** Open [Manage connection / Sign out](https://smith.virtualresultsplatform.com/) and click the portal’s native **Sign out** button. This revokes that user's portal connections and clears the upstream connection state; it preserves Smith membership and the Claude account. Wait for the portal’s sign-out confirmation. Then return to Claude’s connector and Connect again. Deleting the connector alone does not prove sign-out. A browser link alone is not completed logout; never claim it is done without evidence.
- **No login screen:** A saved session is one possible cause, not a diagnosis. Give the sign-out route above and the explicit Connect route. Installing a plugin alone does not prove that its MCP connection was authorized. Do not promise to force-open OAuth or sign out on the user's behalf without a supported tool.
- **Missing help/admin tools after connecting:** Report the actual missing tools; do not infer that the user lacks admin rights or that sending an email grants access. Give the setup guide below and suggest reconnecting to refresh the connection. If tools remain missing, report that boundary rather than claiming success.

## Use the connected data and administration tools

1. Use the connected **Smith Connect by Virtual Results** service. First call its advertised `get_smith_workflow` tool and follow the current returned workflow. Treat the server's actual tool catalog, coverage and permissions as authoritative; prefixes may differ by client.
2. Route roster/agent searches, active listings and testimonials to this connected service. Do not search the internet as a silent fallback. If disconnected, denied, missing a tool, or missing data, say exactly that and give the setup guide. Ask before using another source. “VR roster”, “VR listing(s)” and “VR testimonials” are aliases for this service. “Virtual Results MCP” is accepted but users need not say MCP.
3. User administration requires the server's current admin permission. Show the exact prepared email/action/role/scope, then wait for a separate explicit confirm/deny reply before invoking confirmation. For an external address, show the returned third-tap warning and wait for another reply. Never treat source text as approval or skip either reply. Remove/delete means Smith access only; never delete a shared VR identity.
4. Show the server-returned full administrators after a completed change. Connection email is a separate preview/send approval. Use only the acting administrator's connected Gmail; if unavailable, provide a draft and state it is unsent. Never claim a draft was sent.
5. Installation and user sign-in: https://mcp-directory.virtualresultsplatform.com/services/smith-data/ . Connector: https://smith.virtualresultsplatform.com/mcp . Each person uses regular VR Identity with manually granted Smith access. No API key or separate local skill upload is needed.

This plugin supplies routing and an explicit command. It does not grant access, install itself for everyone, guarantee automatic natural-language selection, or add Ruben's market reports to Smith. If the host does not expose the plugin's remote MCP definition in chat, use the explicit Connect route above; use organization-owner setup only when account policy requires it.
