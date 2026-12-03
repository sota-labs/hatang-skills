---
name: hatang-crm
description: Use when working with customers in Ha Tang (hatang.dev) CRM — syncing customers from your app or store, filtering and segments, stages, labels, custom fields, notes, tasks, purchases made elsewhere, consent, or importing a customer list.
---

# Customers (CRM) with Ha Tang

Every person who chats, buys or is imported is one customer, across channels. Docs: https://hatang.dev/docs/guides/support/customers.md

```ts
import { Hatang } from "@hatang/sdk";
const hatang = new Hatang(); // HATANG_API_KEY with crm:read / crm:write

// Create (409 if the phone, email or external_id already belongs to a customer)
const created = await hatang.chat.customers.create({
  name: "Nguyễn Thu Lan", phone: "0912345678", external_id: "KH-1024",
  stage: "contacted", labels: ["fair-2026"], fields: { city: "Hà Nội", birthday: "1992-12-05" },
});

// Update
await hatang.chat.customers.update("cus_123", { stage: "customer", owner_id: "usr_456", fields: { budget: 15000000 } });

// Filter
const { data } = await hatang.chat.customers.list({
  filters: { match: "all", conditions: [
    { field: "label", op: "in", value: ["vip"] },
    { field: "consent:zbs", op: "neq", value: "opt_out" },
  ] },
});
```

## Rules

- Use `external_id` for your own user or customer id so syncs are idempotent.
- Custom fields must exist first (`hatang.chat.customers.fields.create`); stages and labels are the business's own lists.
- A purchase made outside Ha Tang (shop counter, another system): `customers.recordPurchase(id, { value, ref })`, which also feeds ad conversions.
- Respect consent before messaging (`consent:zbs`, `consent:email`). Saved segments (`customers.segments.create`) drive campaigns.
- Bulk: `customers.import` for a list, `customers.bulk` for labels/stages on many.
- `POST /chat/customers` takes an `Idempotency-Key` (`chat.customers.create(body, { idempotencyKey })`) for retried signups.

## With the MCP server

`list_customers`, `get_customer`, `customer_history`, `create_customer`, `update_customer`, `add_customer_note`, `create_customer_task`, `list_customer_segments`, `create_customer_segment`.
