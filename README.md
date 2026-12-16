# Smith Connect by Virtual Results

## Installation and sign-in

Install or enable the plugin, then **connect separately**: Claude → Customize → Connectors → Smith Connect by Virtual Results → Connect. If absent and permitted, Add custom connector with `https://smith.virtualresultsplatform.com/mcp`; choose **Sign in now** and **Register automatically** if offered. Follow VR Identity authorization with your approved account. Installing the plugin alone does not establish the data connection.

To sign out, switch accounts or clear a remembered connection, open [Manage connection / Sign out](https://smith.virtualresultsplatform.com/) and click **Sign out**. Wait for the portal confirmation, then return to Claude and Connect again. This preserves Smith membership and your Claude account. Deleting the Claude connector alone does not prove logout.


For a personal Claude account, open Customize → Plugins → Add marketplace and use https://github.com/Virtual-Results-Platform/smith-connect-by-virtual-results-public . Select Smith Connect by Virtual Results (smith-connect-by-virtual-results). If your administrator already installed it, enable the existing plugin/connector. Sign in individually. No separate skill upload or API key is required. The marketplace is a public GitHub repository, which Claude web accepts.

Recommended phrasing: **Use Virtual Results to check my listings.** Also: **VR roster**, **VR testimonials**, **VR listings**, or **Use Virtual Results to look up Ryan Rockwood**. Agent Inc is a routing alias; The connector display name is Smith Connect by Virtual Results. Use the explicit plugin command when automatic routing misses. In Claude Code its namespaced command is `/smith-connect-by-virtual-results:vr`; in Claude chat/Cowork type `/` and select the installed command shown by that interface. Native Smith Enterprise installation remains a separate check.

Server-hosted get_smith_workflow provides current shared guidance; the bundle contains only routing/setup and the explicit command. Server guidance updates centrally. Package updates depend on your client; an administrator may need to click Update. Enable marketplace syncing only if that option is available. Installing or updating a plugin does not grant access or reconnect a revoked account.

Guide: https://mcp-directory.virtualresultsplatform.com/services/smith-data/
MCP: https://smith.virtualresultsplatform.com/mcp

Administrators can prepare/confirm member/admin changes, inspect joined/account-created/last-VR-login timestamps, and remove Smith access while preserving the identity and other organizations. External addresses need the extra third confirmation. Connection notifications are drafts until the administrator separately approves and sends through their connected Gmail. No customer email is sent by installing this plugin.

## Personal and Enterprise installation

Both distributions use the same display name, plugin identifier and package version: Smith Connect by Virtual Results (`smith-connect-by-virtual-results`). Do not install both copies in the same account. Separate repository visibility does not create a different product or grant different Smith permissions.

- Personal account: add the public GitHub marketplace above, then install the plugin and connect your approved Smith account.
- Enterprise member: once your organization has distributed the plugin, find it in Customize → Plugins. If installed by default, it is already present; if available to install, select Install. Connect and enable Smith Connect by Virtual Results using your own approved account. Do not add the personal marketplace again.
- Enterprise owner: configure a private GitHub marketplace under Organization settings → Plugins & skills, at https://github.com/Virtual-Results-Platform/smith-connect-by-virtual-results using GitHub org sync (the Claude GitHub App installed on the Virtual-Results-Platform organization). Distribute the same reviewed package as Installed by default (or Available to install if you prefer). Enable Sync automatically once the GitHub App has access to that repository. Organization setup must be completed before sending member installation instructions.

Personal Add marketplace accepts public GitHub repositories; organization GitHub sync can use a private repository. We maintain one package source and publish identical package versions to the two distribution repositories. Updates follow the account/client policy, and organization approval may apply.

Naming follows Anthropic’s recommendation: the marketplace entry and plugin manifest use the same kebab-case identifier. There are no personal/Enterprise suffixes.

References: [Plugin naming](https://code.claude.com/docs/en/plugin-marketplaces#keep-the-entry-name-and-the-manifest-name-the-same), [personal installation](https://support.claude.com/en/articles/13837440-use-plugins-in-claude), [organization distribution](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization).

Claude Code: `/plugin marketplace add Virtual-Results-Platform/smith-connect-by-virtual-results-public`, then `/plugin install smith-connect-by-virtual-results@smith-connect-by-virtual-results`
