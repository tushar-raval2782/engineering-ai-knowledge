---
title: "What a Field Sales Phone Has to Do That the ERP Does Not"
slug: field-sales-phone-and-the-erp
status: draft
created: 2026-12-09
updated: 2026-12-12
content_category: Real-World Software Engineering
topics:
  - Flutter
  - Odoo
  - offline sync
  - field sales
level: intermediate
summary: "A phone for village-route sales saves the order first, then syncs it to Odoo as a pending draft, a confirmed sale, or a paid bill."
---

# What a Field Sales Phone Has to Do That the ERP Does Not

> The ERP is the system of record. The phone has to finish a shop visit in one hand, even when the network drops, and still tell the truth about whether money was collected.

## Introduction

I built a Flutter app for salespeople who walk a village route and take orders at the shop counter. The backend is Odoo 19. The phone signs in to Odoo, then works through four tabs: Home, Cart, Orders, and Routes.

Odoo already has products, customers, and sales orders. The phone is not a smaller ERP. It is the tool you can use while standing at a counter: big product tiles, a cart for one shop, and a clear split between an order that is only booked and an order that was paid.

This note is the design. The app repository is not copied here. At the time of writing the app version is `1.0.20+21`, and a public post from about two months earlier said it had already been in use for three months.

Two LinkedIn posts already describe this work in short form:

- [Evenings, the build loop, and the village route](../../publishing/linkedin/field-sales-evenings-build-loop.md)
- [Three months in: Home, Cart, and Orders](../../publishing/linkedin/field-sales-three-months-in.md)

Why one physical shop had been saved under many names, and how the Routes tab keeps the next order on one customer, is [One shop, one customer on the village route](field-sales-one-shop-one-customer.md).

## Why it matters

A desktop sales screen assumes a desk, a keyboard, and a stable connection. A route does not. The salesperson is ordering for a shop, not for themselves, and the visit has to end in seconds.

Three mistakes are expensive:

- Losing the order because the network blinked.
- Showing a pending booking as if the cash was already collected.
- Creating a second bill because a retry did not know the first request had reached Odoo.

The phone has to make those states visible. Odoo still owns the sale order, the invoice, and the payment.

## How it works

The order is written on the phone first. Each saved order has its own id, and that same id is sent to Odoo with the order. Locally there is one row per id. The row is waiting, sending, sent, or failed.

```mermaid
flowchart TD
  visit[Shop visit] --> save[Save local order]
  save --> queue{Network and session available?}
  queue -->|No| hold[Keep the order waiting]
  queue -->|Yes| sync[Mark it sending and call Odoo]
  sync -->|App killed| reclaim[Next launch sets sending back to waiting]
  sync -->|Odoo accepts| done[Store the Odoo id and mark it sent]
  sync -->|Call fails| err[Mark it failed and keep the local order]
  hold --> queue
  reclaim --> queue
  err --> queue
```

If the app is closed while a row says it is sending, the next launch treats that row as waiting and tries again. One lock stops two sends from running together. The sign-in is refreshed before the queue runs, so a daily expiry does not leave the queue stuck.

The phone calls Odoo. It never opens the database. The three outcomes match the counter, not a generic checkout:

| What the salesperson did | What the phone saved | What Odoo should become |
| --- | --- | --- |
| Book it for later | Booked, not delivered | A shared draft. No payment. |
| Delivered, payment not done | A sale, payment still open | Confirmed sale order only |
| Payment done | Delivered and paid | Confirmed sale, then delivery, invoice, and payment |

A pending order is shared. Another salesperson can open the same draft. If someone else has already confirmed or closed it, the phone tells you to drop that link from the cart before starting a new order. Discarding the link on the phone does not delete the Odoo record.

Routes are how the shop gets onto the cart: weekday, then village tags, then the shop, in walk sequence. That list is what keeps a visit on one customer. The naming problem it replaced is [One shop, one customer on the village route](field-sales-one-shop-one-customer.md). Home is for speed after that shop is selected. Search and labels follow the signed-in user's language. The app ships English and Gujarati.

The catalog can be cached for the visit. The order queue is the part that must survive a dead network. I do not treat the whole app as offline-first.

## Practical example

One shop visit becomes one saved order on the phone. That order carries an id the phone created. The same id goes to Odoo with the customer and the lines. Free items and discounts travel too; they are not what decides whether the retry is safe.

What a retry should guarantee, and what the phone guarantees today, are different:

- The phone will not create a second local order for an id it already has.
- A retry sends the same id.
- The phone stores Odoo's order number only after Odoo returns it.

If the request reached Odoo and the answer never came back, a later retry can still create a second sale unless Odoo treats that id as already received. That check on the server is still open. The saved order has to wait, and it must not become a duplicate bill.

## Real-world application

After the shop is selected, the working loop is Home, Cart, Orders.

Home is tiles and search, sized for a thumb. Cart is quantity, price, discount, and free items, and it is where the phone and Odoo are allowed to disagree until sync. Orders is where a pending booking and a paid bill must look different. A pending order is a promise to deliver. It is not collected money.

The same rule is the one I would reuse on any counter tool in front of an ERP:

1. Save the user's intent locally, with an id the client owns.
2. Sync that id to the server method that knows the business outcome.
3. Keep "booked", "confirmed", and "paid" as separate states on both sides.
4. Make a failed or interrupted sync visible and retryable.
5. Do not let a second device finish a shared draft without telling the first device.

AI is part of how I build this in the evenings. It is not part of the salesperson's job. I use it to draft screens and boilerplate after the layout is decided. I still have to map the real shop: which orders are for today, which are booked ahead, and which button means the cash was taken. The loop is design, build, hit a real bug, understand it, ship.

## Key takeaways

- A field app earns its place by shortening the shop visit, not by exposing more ERP screens.
- Pending and paid are different business events. The UI has to make that obvious.
- The phone's own id is the local identity, and that same id is what travels to Odoo. A retry is safe only when the server honors it.
- Closing the app while an order is sending must not leave it stuck. Treat it as waiting, and try again.
- The hard part is the route, the language, and the money state. Widgets and generated code do not invent those.

## References

- [Odoo 19 developer documentation](https://www.odoo.com/documentation/19.0/developer.html) — module and ORM model I build the server methods against
- [Odoo External API](https://www.odoo.com/documentation/19.0/developer/reference/external_api.html) — how the phone calls Odoo to sync an order
- [Flutter documentation](https://docs.flutter.dev/) — app UI and local persistence
- Public notes already posted: [build loop](../../publishing/linkedin/field-sales-evenings-build-loop.md), [three months in use](../../publishing/linkedin/field-sales-three-months-in.md)
- [One shop, one customer on the village route](field-sales-one-shop-one-customer.md) — contact tags, weekday, and sequence
