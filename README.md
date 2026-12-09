# Moniary plugin for AI agents

Connect [Moniary](https://moniary.com), accounting software for Czech companies and sole traders (OSVČ), to your AI agent. One install gives the agent the Moniary bookkeeper skill and the hosted Moniary MCP server.

Ask it things like:

- "What needs my attention this week?"
- "Help me close last month."
- "Is my DPH return ready for the next deadline?"

Your agent prepares and checks. It asks before it changes data or sends anything outside Moniary, and filing (přiznání k DPH, kontrolní hlášení, souhrnné hlášení, přiznání k dani z příjmů) stays with you in Moniary.

## What is in here

| Path                                                                  | What                                                                                   |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `plugins/moniary/skills/moniary-bookkeeper/SKILL.md`                  | The playbook: weekly check, monthly close, before each deadline, year end, owner calls |
| `plugins/moniary/.mcp.json`                                           | The hosted MCP server, `https://moniary.com/api/mcp`                                   |
| `plugins/moniary/.claude-plugin/plugin.json`                          | Claude Code plugin manifest                                                            |
| `plugins/moniary/.codex-plugin/plugin.json`                           | ChatGPT and Codex plugin manifest                                                      |
| `plugins/moniary/.grok-plugin/plugin.json`                            | Grok plugin manifest                                                                   |
| `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` | Marketplace files for Claude Code and Codex                                            |

## Install

Claude Code:

```text
/plugin marketplace add <this repository>
/plugin install moniary@moniary-plugin
```

Grok: see [Grok](#grok) below.

Other MCP clients can add the server alone: `https://moniary.com/api/mcp` (Streamable HTTP, OAuth sign-in with dynamic client registration).

When the agent first calls Moniary you sign in with your Moniary account and choose which workspaces to share. Revoke a workspace by changing the grant in Moniary.

## Grok

Grok Build: install the plugin from the xAI plugin marketplace (the entry points at `plugins/moniary` in this repository).

Grok Bot: in a chat, write "Add a custom MCP server named moniary at https://moniary.com/api/mcp", then sign in with your Moniary account on the Connect card that appears. In the desktop app you can instead use Connect apps, Add a custom connector (bottom of the panel), Remote HTTPS, URL `https://moniary.com/api/mcp`, then Add plugin.

## Network and credentials

The plugin runs no code on your machine: it is a skill (Markdown) and one MCP server entry. Its only network endpoint is `https://moniary.com/api/mcp`. It needs no API key and no environment variable; you sign in with your Moniary account (OAuth with PKCE, dynamic client registration), and the access token stays with your agent client. See [`plugins/moniary/README.md`](plugins/moniary/README.md).

## Team admins

If your organisation restricts MCP servers, allow `https://moniary.com/api/mcp`. Sign-in goes through `https://moniary.com/oauth/consent`.

## Privacy and terms

[Privacy policy](https://moniary.com/en/privacy-policy) · [Terms of service](https://moniary.com/en/terms-of-service) · support@moniary.com

## License

MIT
