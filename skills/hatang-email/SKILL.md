---
name: hatang-email
description: Use when sending email with Ha Tang (hatang.dev): transactional email from Node.js, Python, Rust or SMTP, sending domains and DNS, templates, broadcasts to contacts and segments, automations, receiving and shared inboxes, delivery webhooks, or migrating from Resend.
---

# Email with Ha Tang

The Ha Tang email API is Resend-compatible (`POST https://api.hatang.dev/emails`), with SMTP as well. Docs: https://hatang.dev/docs/guides/email/overview.md

## Send

```ts
import { Hatang } from "@hatang/sdk"; // npm install @hatang/sdk
const hatang = new Hatang(); // reads HATANG_API_KEY (scope email:send)
const { data, error } = await hatang.emails.send(
  { from: "Acme <orders@example.com>", to: "lan@example.net", subject: "Order #1024 is confirmed", html: "<p>…</p>", text: "…" },
  { idempotencyKey: "order-1024-confirmation" },
);
if (error) throw new Error(`${error.name}: ${error.message}`);
```

Python: `pip install hatang`, `Hatang().emails.send({...})`. Send only from server code (Server Action, Route Handler, API route): the key is a secret.

## Rules

- `from` must be on a domain verified under **Email → Domains**. Add it with `domains.create`, publish the DKIM, SPF and return-path records it returns, then `domains.verify`. Guide: https://hatang.dev/docs/guides/email/domains.md
- Always pass an idempotency key for sends that can be retried (`emails.send`, `batch.send`).
- Test with `delivered@`, `bounced@`, `complained@` and `suppressed@test.hatang.dev` (a `+label` is allowed): nothing is sent, the events and webhooks are real. While no domain is verified, send from `onboarding@test.hatang.dev` (test addresses only). Never test with real people's addresses. Guide: https://hatang.dev/docs/guides/email/test-addresses.md
- Webhooks on a laptop: `npx @hatang/cli webhooks listen --forward-to http://localhost:3000/webhooks/hatang`.
- Templates: create a draft, `templates.publish`, then send with `template: { id, variables }`. Guide: https://hatang.dev/docs/guides/email/templates.md
- Broadcasts go to a segment (`segment_id`); include `{{{UNSUBSCRIBE_URL}}}` and test on a small segment first. `broadcasts.send(id, { scheduledAt })` schedules. Guide: https://hatang.dev/docs/guides/email/broadcasts.md
- Delivery events (`email.delivered`, `email.bounced`, `email.complained`) come by webhook: verify with `constructWebhookEvent(rawBody, headers, secret)` on the raw body. Guide: https://hatang.dev/docs/guides/getting-started/webhooks.md
- Bounced and complained addresses are suppressed automatically: https://hatang.dev/docs/guides/email/suppressions-and-bounces.md
- Receiving, shared inboxes (support@…) and team@ forwarding: https://hatang.dev/docs/guides/email/receiving.md, https://hatang.dev/docs/guides/email/inboxes.md
- Coming from Resend: swap the import and base URL, see https://hatang.dev/docs/guides/email/migrate-from-resend.md

## With the MCP server

Connected to `https://api.hatang.dev/mcp`: `send_email`, `list_emails`, `list_domains`, `create_domain`, `verify_domain`, templates, `create_broadcast` / `send_broadcast`, contacts, automations, webhooks and inbox tools. Ask the user before `send_broadcast`.
