# Mookabi integrations

Integrations for connecting to [Mookabi](https://mookabi.com): search, recommendations and personalization for travel
apps.

## Agents

[`agents/`](agents) is a plugin that connects your agent to Mookabi's MCP server, `https://mcp.mookabi.com`. Your agent
can then set up and run your Mookabi with you: connect your catalogue feed, map its fields, watch it run, read your
search metrics, and manage your team and alerts.

The agent signs in through your browser with your Mookabi account, so no key is copied into it. It acts as you, at your
level, and what it changes is in your client's audit log under your name.

The plugin is written to the open [Agent Plugins](https://agent-plugins.org) format, which Codex, Cursor, GitHub Copilot
and VS Code load, with a small manifest of its own for Claude Code.

### Install

**Claude Code:**

```text
/plugin marketplace add mookabi-com/integrations
/plugin install mookabi@mookabi
```

Then run `/mcp`, choose `mookabi`, and sign in.

**Claude** (claude.ai and the desktop app): add a custom connector in Settings → Connectors with the address
`https://mcp.mookabi.com`.

**Codex:** `codex plugin marketplace add mookabi-com/integrations`, then install Mookabi from the Plugins directory.

**Any other agent that supports MCP:** add `https://mcp.mookabi.com` as a remote MCP server. Sign-in works for agents
that finish it on `localhost`. If yours finishes it on another address, write to [hello@mookabi.com](mailto:hello@mookabi.com)
and we'll allow it.

### What your agent can do

| Area | Tools |
|---|---|
| You and your clients | `get_me`, `list_clients` |
| Feed | `list_credentials`, `get_feed`, `save_feed`, `test_feed`, `list_feed_runs`, `get_feed_status`, `rerun_feed`, `delete_credential` |
| Field mapping | `list_mappable_fields`, `get_mapping`, `save_mapping`, `list_mapping_versions` |
| Metrics and audit log | `query_metrics`, `query_metrics_range`, `get_audit_log` |
| Team | `list_team`, `invite_person`, `change_level`, `remove_person` |
| Alerts | `get_my_alerts`, `test_my_alerts`, `list_client_alerts`, `change_client_alert`, `get_client_alert_history`, and Mookabi's own alerts for operators |
| API keys and licenses | `list_api_keys`, `delete_api_key`, `list_licenses`, `revoke_license` |

- **Your level decides.** A client user can read. A client admin can change things too. The agent gets an error where
  you would.
- **It asks first.** The server tells the agent to ask you before it deletes or removes anything, re-runs a feed, or
  gives someone access.
- **A mapping only grows.** The agent can add fields to your mapping, but not rename or drop one, since your app reads
  search's answers by those names.

### What stays in the console

Anything that would pass a secret through the agent is done in the console at
[account.mookabi.com](https://account.mookabi.com). The agent tells you where:

- creating an API key: your client's API page;
- issuing a license: the Licenses page;
- adding storage credentials: your client's Settings page;
- your Slack alert address: your Alerts page.

### Signing in

The agent stays signed in for up to 30 days, or 7 days without use. Then it asks you to sign in again.

## Privacy

Mookabi's [privacy policy](https://mookabi.com/privacy.html) covers what the MCP server records about your agent: its
sign-in, and the changes it makes in your name.

## License

The files in this repository are under the [MIT License](LICENSE). Mookabi's service itself is under your agreement with
Mookabi.
