# Jayer plugin 1.0.0

One package for Claude and Codex: two skills (`connect`, `build`) plus Jayer's hosted MCP server at https://jayer.ai/mcp. It bundles no API keys, tokens or application code: the connection is made by the client's own OAuth flow, where you sign in to Jayer and press Allow.

## Install

Download the marketplace bundle (`jayer-plugins-1.0.0.zip`) linked from https://jayer.ai/mcp/setup and check it against `SHA256SUMS.txt` beside it. In the extracted `jayer-plugins` folder:

Claude Code:

```sh
claude plugin marketplace add /path/to/jayer-plugins
claude plugin install jayer@jayer-plugins
```

Codex:

```sh
codex plugin marketplace add .
codex plugin add jayer@jayer-plugins
```

Restart or reload the client to load the skills, then complete its OAuth flow for the Jayer server. Ask the client to connect to Jayer: it calls `status`, which names your account and lists your projects.

To try the plugin folder for one Claude Code session:

```sh
claude --plugin-dir /absolute/path/to/jayer
```

Without plugins, add `https://jayer.ai/mcp` as a custom connector (Claude, ChatGPT) or MCP server (Cursor, Codex, VS Code) instead; the setup page shows how for each app.

## Agent reference

The build skill's [agent guide](skills/build/references/agent-guide.md) is the exact text the server sends on connect, also live at https://jayer.ai/agents.md. [Layer specs](skills/build/references/layer-specs.md) has a worked `add_layers` call.

## Use

- Connect to my Jayer account.
- Add a pricing section to the Home page of my Jayer project, using its own colours and text styles.
- Publish my Jayer site.

You can disconnect the app at any time in Jayer: Settings → Account → Connected AI apps.
