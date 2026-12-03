---
name: hatang-einvoice
description: Use when issuing Vietnamese e-invoices (hóa đơn điện tử, VAT invoices) with Ha Tang (hatang.dev) — an invoice issued automatically when a payment is paid, a standalone invoice, drafts and publishing to the tax office, emailing the PDF, replacements and failures.
---

# E-invoices with Ha Tang

Ha Tang issues invoices under the business's tax code through its own account at an e-invoice provider, connected once in **Payments settings → Invoice providers**. Docs: https://hatang.dev/docs/guides/payments/einvoices.md

## With a payment (issued once paid)

```ts
const { data: payment, error } = await hatang.payments.createOrder({
  order_id: "SO-1002", amount: 275_000, ipn_url: "https://shop.example.com/api/hatang/ipn",
  invoice: {
    mode: "publish",
    buyer: { name: "Nguyen Van Khach", tax_code: "0109876543", email: "accounting@example.com" },
    items: [{ name: "September service plan", quantity: 1, unit_price: 250_000, vat_rate: 10 }],
  },
});
```

The IPN and `payments.get` carry `payment.invoice` (status and number).

## On its own

```ts
const { data: invoice, error } = await hatang.einvoices.create({
  mode: "draft", // or "publish"
  transaction_id: "txn_123", // or payment_id, or neither
  buyer: { name: "Nguyen Van Khach" },
  items: [{ name: "Coffee beans 1 kg", quantity: 1, unit_price: 91_667, vat_rate: 8 }],
});
await hatang.einvoices.publish(invoice.id); // sends it to the tax office for its code
```

## Rules

- `unit_price` is before VAT; `vat_rate` is 0, 5, 8, 10, -1 (not subject) or -2 (not declared).
- A published invoice cannot be deleted, only replaced (`einvoices.replace(id, { reason, ... })`). Ask the user before publishing.
- `failed` invoices: read `einvoices.history(id)`, fix, `einvoices.retry(id)`. `sendEmail(id)` re-sends the PDF.
- In development, connect the provider's demo account: sandbox invoices never reach the tax office.
- Key scope: `payments:write`.
- Create invoices with an `Idempotency-Key` from your order or payment id (`einvoices.create(body, { idempotencyKey })`), so a retry never issues two invoices.

## With the MCP server

`list_einvoices`, `get_einvoice`, `create_einvoice`, `publish_einvoice` (ask first), `send_einvoice_email`.
