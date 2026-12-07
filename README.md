# Jayer plugin for Claude Code and Codex

The official [Jayer](https://jayer.ai) plugin: two skills (`connect`, `build`) and Jayer's hosted MCP
server, `https://jayer.ai/mcp`. With it, your agent builds and edits websites in your own Jayer
projects: pages, layouts, components, brand tokens and CMS content. It holds no keys or tokens:
you sign in to Jayer with the client's own OAuth flow and press Allow.

## Install

Claude Code:

```
/plugin marketplace add rajjobalia10/jayer-plugin
/plugin install jayer@jayer-plugins
```

Then run `/mcp` and choose Authenticate on `jayer`.

Codex:

```
codex plugin marketplace add rajjobalia10/jayer-plugin
codex plugin add jayer@jayer-plugins
codex mcp login jayer
```

Claude on the web, desktop and mobile: add the Jayer connector from Settings → Connectors.

## Links

- Docs: https://jayer.ai/docs/agents · https://jayer.ai/docs/mcp-server
- Privacy policy: https://jayer.ai/legal/privacy · Terms: https://jayer.ai/legal/terms
- Support: raj@rivesa.ai
