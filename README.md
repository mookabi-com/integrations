# Mookabi integrations

Integrations for connecting to Mookabi.

## Agents

[`agents/`](agents) is a plugin that connects a coding agent to Mookabi's MCP server, `https://mcp.mookabi.com`. The agent
signs in through your browser with your Mookabi account, so no key is copied into it. It's written to the open
[Agent Plugins](https://agent-plugins.org) format, which Codex, Cursor, GitHub Copilot and VS Code load, with a small
manifest of its own for Claude Code.

Not live yet: the MCP server is still being built.

Claude Code:

```text
/plugin marketplace add mookabi-com/integrations
/plugin install mookabi@mookabi
```

Codex: `codex plugin marketplace add mookabi-com/integrations`, then install Mookabi from the Plugins directory.

Any other agent that supports MCP: add `https://mcp.mookabi.com` as a remote MCP server.
