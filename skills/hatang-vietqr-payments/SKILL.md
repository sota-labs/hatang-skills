---
name: hatang-vietqr-payments
description: Use when accepting payments in Vietnam with Ha Tang (hatang.dev) — VietQR bank-transfer payments into the business's own bank account, checkout pages, signed IPN callbacks, verifying a payment before fulfilling an order, bank connections and transactions, development vs production.
---

# VietQR payments with Ha Tang

Ha Tang watches the business's own bank account: you create a payment with an amount, the buyer scans a VietQR code, Ha Tang matches the transfer and calls your server. Docs: https://hatang.dev/docs/guides/payments/overview.md

## Flow

```ts
import { Hatang, constructIpnEvent, HatangSignatureError } from "@hatang/sdk";
const hatang = new Hatang(); // HATANG_API_KEY (payments:write); HATANG_ENVIRONMENT=development while building

// 1. Create and redirect
const { data: payment, error } = await hatang.payments.createOrder({
  order_id: "SO-1001", amount: 150_000, description: "Order #1001",
  return_url: "https://shop.example.com/orders/SO-1001", ipn_url: "https://shop.example.com/api/hatang/ipn",
});
if (error) throw new Error(`${error.name}: ${error.message}`);
// redirect(payment.checkout_url) or draw payment.qr.image_url

// 2. IPN route: verify on the RAW body
export async function POST(req: Request) {
  const raw = await req.text();
  try {
    const ipn = await constructIpnEvent(raw, req.headers, process.env.HATANG_SECRET_KEY!);
    if (ipn.data.status === "paid" || ipn.data.status === "overpaid") await markOrderPaid(ipn.data.metadata.order_id as string); // idempotent
    return new Response(null, { status: 200 });
  } catch (err) {
    if (err instanceof HatangSignatureError) return new Response(null, { status: 401 });
    throw err;
  }
}

// 3. Before fulfilling (e.g. on the return page): confirm on the server
const { data: check } = await hatang.payments.verify(paymentId, { order_id: "SO-1001", amount: 150_000 });
if (check?.verified) await fulfil("SO-1001");
```

## Rules

- Build in `development`: no money moves; settle with `hatang.payments.simulateTransfer({ payment_id })` or the checkout page's button. Guide: https://hatang.dev/docs/guides/payments/environments.md
- Never trust the browser redirect alone; `payments.verify` or the signed IPN decides.
- The IPN can repeat: make fulfilment idempotent. `HATANG_SECRET_KEY` comes from **Payments settings → Integration keys** of the same environment.
- Amounts are integers in VND.
- Linking the bank account, statuses, overpaid/underpaid, go-live: https://hatang.dev/docs/guides/payments/bank-connections.md, https://hatang.dev/docs/guides/payments/payment-results.md, https://hatang.dev/docs/guides/payments/go-live.md
- Want an invoice too? See the `hatang-einvoice` skill (`invoice` block on the payment).

## With the MCP server

`create_payment`, `get_payment`, `list_payments`, `cancel_payment`, `simulate_transfer` (development), `list_bank_connections`, `list_transactions`. Use the development environment for tests (sign in with "Development", or `?environment=development` on the MCP URL).
