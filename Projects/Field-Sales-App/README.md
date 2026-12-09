# Field Sales App

Android app for a village sales route. The salesperson finishes a shop from the phone. Odoo 19 stays the system of record.

The Flutter project is kept outside this hub. Code, release builds, and connection settings are not stored here.

## What this hub keeps

| Piece | Where |
| --- | --- |
| Technical article (draft) | [What a Field Sales Phone Has to Do That the ERP Does Not](../../Real-World-Experience/Lessons-Learned/field-sales-phone-and-the-erp.md) |
| Technical article (draft), one shop | [One Shop, One Customer on the Village Route](../../Real-World-Experience/Lessons-Learned/field-sales-one-shop-one-customer.md) |
| LinkedIn post, build loop | [Evenings after work](../../publishing/linkedin/field-sales-evenings-build-loop.md) |
| LinkedIn post, three months in use | [Home, Cart, and Orders](../../publishing/linkedin/field-sales-three-months-in.md) |
| LinkedIn draft, 12 Dec 2026 | [One shop, one customer](../../publishing/linkedin/2026-12-12-field-sales-one-shop-one-customer.md) |

## What the app is responsible for

- Sign in as the salesperson against Odoo.
- Home, Cart, Orders, and Routes (weekday → village → shop).
- English and Gujarati, following the Odoo user's language.
- Save the order on the phone, then sync it.
- Keep a booked order visually separate from a paid bill.

## What stays out of this repository

Server URLs, database names, passwords, the release APK, and real shop orders. Screenshots from the LinkedIn posts are not stored here, because they show live shop and price details.

## Stack, as built

- Flutter (Dart), Android release APK
- Odoo 19 over JSON-RPC
- Local order queue on the device
- Figma for the phone layout

Portfolio area: **Real-World Software Engineering** and **AI in Practical Development** (AI is used in the evening build loop, not inside the salesperson's workflow).
