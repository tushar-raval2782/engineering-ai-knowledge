# LinkedIn publishing

GitHub holds the detailed article and the code. LinkedIn distributes a short version and links back here. A post is written only after the GitHub article exists, so the public note and the technical source stay in step.

## Cadence

Target: **three posts a week**.

A week can mix:

- a knowledge post based on a published article
- a practical note based on a code example or mini-project
- a short lesson from debugging, review, or delivery

Skip a slot rather than publish a topic that is not documented here yet.

## Workflow

```mermaid
flowchart LR
  article[GitHub article published] --> post[Draft the LinkedIn post]
  post --> review[Check claims against the article]
  review --> publish[Publish]
  publish --> feedback[Save useful feedback]
  feedback --> revise[Update the GitHub article]
```

## What a post contains

Write the post as its own note. Do not paste the article.

1. **Hook** — the decision or mistake the post is about, in one or two sentences.
2. **Insight** — the mechanism, in plain language, with one concrete detail from the article.
3. **Example** — a small before/after, a code-level observation, or a boundary ("I would still review this by hand").
4. **Close** — one takeaway, then the link to the GitHub article.

Keep the post in the range of a normal professional update. Put diagrams, full snippets, and references in the article.

## File convention

Save each post next to its publishing date:

```text
publishing/linkedin/YYYY-MM-DD-slug.md
```

Front matter:

```yaml
---
title: ""
date: YYYY-MM-DD
article: ../../AI/AI-Agents/ai-agents-vs-traditional-automation.md
status: draft
---
```

When a post is published, set `status: published`. If comments reveal a gap, fix the GitHub article first, then decide whether the post needs a follow-up.

## Already published

These two posts went out before the GitHub article existed. The text here matches those posts.

| Post | File | Status |
| --- | --- | --- |
| Evenings after work: the field sales build loop | [field-sales-evenings-build-loop.md](field-sales-evenings-build-loop.md) | [Published](https://lnkd.in/p/dKjjC6KG) |
| Three months in: Home, Cart, and Orders | [field-sales-three-months-in.md](field-sales-three-months-in.md) | [Published](https://lnkd.in/p/dEC235vN) |

The longer notes are the drafts [field sales phone and the ERP](../../Real-World-Experience/Lessons-Learned/field-sales-phone-and-the-erp.md) and [one shop, one customer](../../Real-World-Experience/Lessons-Learned/field-sales-one-shop-one-customer.md).

## Drafted, not published

| Post | File | Article |
| --- | --- | --- |
| One shop, one customer: the Routes tab (12 Dec 2026, short summary plus the article link) | [2026-12-12-field-sales-one-shop-one-customer.md](2026-12-12-field-sales-one-shop-one-customer.md) | [Village route](../../Real-World-Experience/Lessons-Learned/field-sales-one-shop-one-customer.md) |

The first public post also promised how a saved order waits until sync. That post is still open. This draft is the customer-identity half: one shop, one partner, picked from the route.

## Still queued

| When the article exists | Post |
| --- | --- |
| AI Agents vs Traditional Automation | Not drafted |
| Understanding LLMs: A Developer's Perspective | Not drafted |
| What Is RAG and Why Does It Matter? | Not drafted |
| MCP Explained for Software Engineers | Not drafted |
| How AI Is Changing the Way We Build Software | Not drafted |

No new post is drafted until its article exists.
