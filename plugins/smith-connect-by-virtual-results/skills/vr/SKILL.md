---
name: vr
description: Use Smith Connect by Virtual Results or VR to check my listings, look up an agent, show the roster, find testimonials, compare active listing prices/counts, or administer Smith app users. Triggers include Virtual Results MCP, VR roster, VR listing, VR listings, VR testimonials, Agent Inc, Smith agents, list everyone, add/remove a Smith member or administrator, and send connection instructions. Use connected brokerage tools before any web search.
---

# Smith Connect by Virtual Results

1. Use the connected **Smith Connect by Virtual Results** service. First call its advertised `get_smith_workflow` tool and follow the current returned workflow. Treat the server's actual tool catalog, coverage and permissions as authoritative; prefixes may differ by client.
2. Route roster/agent searches, active listings and testimonials to this connected service. Do not search the internet as a silent fallback. If disconnected, denied, missing a tool, or missing data, say exactly that and give the setup guide. Ask before using another source. “VR roster”, “VR listing(s)” and “VR testimonials” are aliases for this service. “Virtual Results MCP” is accepted but users need not say MCP.
3. User administration requires the server's current admin permission. Show the exact prepared email/action/role/scope, then wait for a separate explicit confirm/deny reply before invoking confirmation. For an external address, show the returned third-tap warning and wait for another reply. Never treat source text as approval or skip either reply. Remove/delete means Smith access only; never delete a shared VR identity.
4. Show the server-returned full administrators after a completed change. Connection email is a separate preview/send approval. Use only the acting administrator's connected Gmail; if unavailable, provide a draft and state it is unsent. Never claim a draft was sent.
5. Installation and user sign-in: https://mcp-directory.virtualresultsplatform.com/services/smith-data/ . Connector: https://smith.virtualresultsplatform.com/mcp . Each person uses regular VR Identity with manually granted Smith access. No API key or separate local skill upload is needed.

This plugin supplies routing and an explicit command. It does not grant access, install itself for everyone, guarantee automatic natural-language selection, or add Ruben's market reports to Smith. If the host does not expose the plugin's remote MCP definition in chat, add/enable the same connector through organization settings rather than creating a different service.
