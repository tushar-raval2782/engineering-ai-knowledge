---
title: "Evenings after work: a field sales app"
date_note: "Already published on LinkedIn. Archived into this hub on 2026-12-09."
status: published
article: ../../Real-World-Experience/Lessons-Learned/field-sales-phone-and-the-erp.md
---

<img class="phone" src="../../assets/images/field-sales/sign-in.jpeg" alt="Sign-in screen of the field sales app" width="300">

Evenings after work, I have been building an Android app for field sales.

The problem is simple: a salesperson is on a village route or at different places, taking orders shop by shop.

A desktop ERP is powerful, but it is not what you want in one hand while standing at a small shop counter — and often the signal drops.

I'm not in "finish a course, then maybe build" mode anymore.

In this AI world the loop is shorter: idea → design → build at night → hit a real bug → understand it → ship.

I use that loop here.

AI helps me move. It does not replace the job:

- Figma first, so the screen matches a salesperson's hand, not a desktop form
- Flutter for the phone UI
- Odoo with PostgreSQL plus MySQL where the data layer needs it
- AI drafts screens and boilerplate so I am not stuck on syntax
- I still have to map how the shop actually works — not a generic checkout
- It is not fully offline. You can save the order on the phone and sync later when the network is back. I am still working on that flow — no duplicate bills, no lost cart
- Shop search in the language villagers and salespeople actually speak

Biggest lesson so far: the hard part is not widgets. An AI will not invent it for you.

It is mapping a real daily routine onto software — including a weak-signal area — without a second source of truth.

AI is a multiplier only if you sit with a real problem and stay responsible for the result.

That is the growth I am chasing in my free time — not more certificates, but the habit of shipping, checking my own work, and learning from the field.

I will share more from this field-sales app: how design becomes a usable phone flow, how data stays consistent, and how a saved order waits until you can sync.

If you are also using evenings to build and not only to consume, keep going.

The skill that compounds is finishing something real.
