# Ha Tang skills and agent plugin

Skills that teach AI coding agents (Claude Code, Cursor, Codex, Copilot, Gemini CLI and others that read
`SKILL.md`) how to build with [Ha Tang](https://hatang.dev) (Hạ Tầng).

```bash
npx skills add sota-labs/hatang-skills
```

| Skill | When it is used |
|---|---|
| `hatang` | Any Ha Tang work: which SDK, keys, `{ data, error }`, idempotency, webhooks |
| `hatang-email` | Transactional email, domains, templates, broadcasts, automations, inboxes |
| `hatang-support-chat` | The chat widget and app SDKs, signed identity, the support inbox, AI knowledge |
| `hatang-vietqr-payments` | VietQR bank-transfer payments, IPN, verify before fulfilling |
| `hatang-einvoice` | Vietnamese e-invoices (hóa đơn điện tử) |
| `hatang-crm` | Customers, segments, stages, fields, purchases, consent |
| `hatang-orders` | Products, orders, coupons, COD, shipments |
| `hatang-marketing` | Zalo ZBS, campaigns, ad conversions and audiences |

The same repository is a plugin for Cursor (`.cursor-plugin/plugin.json`) and for Codex and other tools that read
[Agent Plugins](https://agent-plugins.org) (`plugin.json`, `mcp.json`): the skills, a rule, and the hosted MCP server.

Pair them with the hosted MCP server, `https://api.hatang.dev/mcp`, so the agent can read the docs and act on your
business after you sign in. Setup for each tool: https://hatang.dev/docs/guides/integrations

MIT licensed. Generated from the Ha Tang monorepo (`integrations/agents/plugin` and `integrations/agents/skills`); changes go there.
