---
name: connect
description: Connect this AI client to the person's Jayer account through the Jayer MCP server, and diagnose missing Jayer tools or a refused connection. Use for Jayer connection setup, not for other MCP servers.
---

# Connect to Jayer

Use the Jayer MCP server bundled with this plugin at `https://jayer.ai/mcp`. The host may prefix tool names; pick the connected Jayer server's `status` tool by its name and schema instead of inventing a prefix.

If the Jayer tools are missing, use the host's own MCP authentication flow (for example `/mcp` → Authenticate in Claude Code, `codex mcp login jayer` in Codex) and the [setup page](https://jayer.ai/mcp/setup). Installing the plugin is not the same as being connected. The person signs in to Jayer and presses Allow on a Jayer page; you never see, ask for or store a password or token. Never paste tokens into chat, plugin files or scripts, and do not change other connectors or the host's permission settings.

Call `status`. It names the signed-in account, lists the projects with each one's editor link, and says which project later calls default to. If it fails with an authorization error, the connection was never made, has expired, or the person disconnected it in Jayer (Settings → Account → Connected AI apps): ask them to connect again from the host, then call `status` again. If it still fails, report exactly what it said and stop. Do not claim success and do not build somewhere else instead.

Connecting only reads. Do not create, rename or change a project to test the connection.

When connected, read the [build skill](../build/SKILL.md) before changing anything, and report the account and project you will work in.
