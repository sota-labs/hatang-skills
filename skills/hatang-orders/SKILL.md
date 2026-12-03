---
name: hatang-orders
description: Use when selling through Ha Tang (hatang.dev) — products and variants, orders created in a conversation or from your backend, coupons, cash on delivery, payment links, GHN/GHTK shipments, and order webhooks.
---

# Products and orders with Ha Tang

Products are sold inside the support conversations (cards, carts, payment links) or through the API. Docs: https://hatang.dev/docs/guides/support/orders.md

```ts
const hatang = new Hatang(); // products:write

// Product
await hatang.chat.products.create({ name: "Oolong tea 200g", sku: "OOL-200", price: 180000, stock: 50, category: "Tea" });

// Order (in a conversation; send_card shows it to the customer)
const { data: order, error } = await hatang.chat.orders.create({
  conversation_id: "cnv_123",
  items: [{ product_id: "prd_123", name: "Oolong tea 200g", variant: "Gift box", price: 180000, quantity: 2 }],
  shipping: 30000, coupon_code: "TET10",
  shipping_address: { name: "Lan", phone: "0912345678", address: "12 Lý Thường Kiệt, Hoàn Kiếm" },
  send_card: true,
});

// Payment link (VietQR) and updates
await hatang.chat.orders.paymentLink(order.id);
await hatang.chat.orders.update("DH000124", { status: "cancelled", cancel_reason: "Khách đổi ý" });
```

## Rules

- Prices are integers in VND. Order codes (`DH…`) work wherever an id does.
- Cash on delivery: `orders.codCollected(id)` once the carrier pays out.
- Shipments: `orders.quoteShipment(id)` then `orders.createShipment(id, …)` with a connected carrier (GHN, GHTK). `shipments.cancel/refresh`.
- Coupons: `chat.coupons.create/check`.
- Follow order changes by webhook (`chat.order.created`, `chat.order.paid`, `chat.order.updated`, `chat.order.shipment_updated`) rather than polling.
- Create orders with an `Idempotency-Key` built from your own order id (`chat.orders.create(body, { idempotencyKey })`), so a retried checkout makes one order.

## With the MCP server

`list_products`, `search_products`, `get_product`, `create_product`, `update_product`, `list_orders`, `get_order`, `create_order`, `update_order_stage`, `send_payment_link`, `list_order_shipments`, `list_coupons`.
