# Moniary

Moniary is accounting software for Czech companies and sole traders (OSVČ). This plugin gives your AI agent the Moniary bookkeeper skill and the hosted Moniary MCP server (`https://moniary.com/api/mcp`).

Ask it "What needs my attention this week?", "Help me close last month" or "Is my DPH return ready for the next deadline?". The agent prepares and checks the books; it asks before it changes data or sends anything outside Moniary, and you file in Moniary yourself.

## Network and credentials

- Endpoint: `https://moniary.com/api/mcp` (hosted MCP server, Streamable HTTP). The plugin calls nothing else.
- Credentials: none to configure. No API key, no environment variable. On first use you sign in with your Moniary account (OAuth, PKCE `S256`, dynamic client registration) at `https://moniary.com/oauth/consent`; the token is held by your agent client and can be revoked in Moniary.
- The plugin ships no scripts, hooks or binaries. It is a skill (`skills/moniary-bookkeeper/SKILL.md`) and the server entry in `.mcp.json`.

## Install in Grok Bot

In a Grok Bot chat, write: "Add a custom MCP server named moniary at https://moniary.com/api/mcp". A Connect card appears; sign in with your Moniary account.

In the Grok Bot desktop app you can also use Connect apps, then Add a custom connector (bottom of the panel), Remote HTTPS, URL `https://moniary.com/api/mcp`, then Add plugin.

Grok Build installs the whole plugin from the xAI plugin marketplace.

## Sign-in

On first use you sign in with your Moniary account and choose which workspaces to share. If your organisation restricts MCP servers, allow `https://moniary.com/api/mcp`.

[Privacy policy](https://moniary.com/en/privacy-policy) · [Terms of service](https://moniary.com/en/terms-of-service) · support@moniary.com
