---
name: hatang-marketing
description: Use when doing marketing with Ha Tang (hatang.dev) — Zalo ZBS template messages, message campaigns to customer segments, ad audiences, ad conversions to GA4, Meta and Google Ads, purchases recorded from outside, and UTM tracking.
---

# Marketing with Ha Tang

Docs: https://hatang.dev/docs/guides/marketing/overview.md

## Zalo ZBS (one message)

```ts
const { data, error } = await hatang.chat.zbs.send({
  account_id: "cha_123", // the connected Zalo OA
  template_id: "231234", // an approved template
  phone: "0912345678",
  template_data: { customer_name: "Lan", order_code: "DH1024" },
});
```

Zalo charges per message; list templates and quota with `hatang.chat.zbs.templates("cha_123")`. Key scope `crm:write`. Guide: https://hatang.dev/docs/guides/support/zbs.md

## Campaigns (many customers)

```ts
const { data: campaign } = await hatang.marketing.campaigns.create({
  channel: "zbs", name: "Tết 2027", segment_id: "seg_123",
  content: { account_id: "cha_123", template_id: "231234", mapping: { customer_name: "customer.name", code: "text:TET27" } },
});
await hatang.marketing.campaigns.reach(campaign.id); // how many it will reach
await hatang.marketing.campaigns.send(campaign.id, "2026-12-02T09:00:00+07:00"); // or now without a time
```

Ask the user before sending: a campaign messages every customer in the segment. Guide: https://hatang.dev/docs/guides/marketing/campaigns.md

## Conversions and ad audiences

- Purchases flow to GA4, Meta CAPI and Google Ads automatically once connected; read `hatang.chat.conversions.list/stats`, resend failed ones. Record offline purchases with `chat.customers.recordPurchase(id, { value, ref })`. Guide: https://hatang.dev/docs/guides/marketing/conversions.md
- Customer segments become ad audiences: https://hatang.dev/docs/guides/marketing/ad-audiences.md

## With the MCP server

`list_marketing_campaigns`, `create_marketing_campaign`, `send_marketing_campaign` (ask first), `list_ad_sources`, `create_ad_segment`, `list_conversions`, `conversion_stats`, `record_purchase`, `list_zbs_templates`, `send_zbs` (ask first).
