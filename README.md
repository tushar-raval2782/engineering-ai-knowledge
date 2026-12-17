# Engineering & AI Knowledge Hub

A practical knowledge hub documenting my journey through AI, software engineering, Python, system design, and real-world development experiences.

This is a long-term engineering portfolio. I study a topic, try it in code when a small example can prove the idea, and write it up so another developer can follow the same path. Articles are added one at a time, after I understand the subject well enough to explain it.

## Start here

| | |
| --- | --- |
| **Article index** | [INDEX.md](INDEX.md) — one page per category |
| **Article template** | [templates/article-template.md](templates/article-template.md) |
| **How to write an article** | [templates/README.md](templates/README.md) |
| **LinkedIn workflow** | [publishing/linkedin/README.md](publishing/linkedin/README.md) |

## Six knowledge areas

An article lives in the folder that matches its subject. The index records which of these six areas it belongs to.

| Area | What I document | Where it lives |
| --- | --- | --- |
| AI Learning Journal | Models, retrieval, protocols, and the limits I run into while learning them | [AI](AI/README.md) |
| Real-World Software Engineering | Python, data, backend design, Odoo, debugging, and performance | [Software Engineering](Software-Engineering/README.md), [Odoo](Odoo-Development/README.md), [Experience](Real-World-Experience/README.md) |
| Engineering Concepts Simplified | One concept, with a diagram and a small example | Tagged in the [index](INDEX.md); filed under its subject folder |
| AI in Practical Development | Agents, automation, and small projects that do a real job | [AI](AI/README.md), [Projects](Projects/README.md) |
| Developer Growth & Experience | What changed in how I design, review, and ship software | [Real-World Experience](Real-World-Experience/README.md) |
| Tools | Tools that connect design, the app, the ERP, and GitHub | [Tools](categories/tools.md) |

## Repository map

```text
engineering-ai-knowledge/
├── README.md
├── INDEX.md
├── templates/
│   └── article-template.md
├── AI/
│   ├── LLM-Fundamentals/
│   ├── RAG/
│   ├── AI-Agents/
│   ├── MCP/
│   └── AI-Automation/
├── Software-Engineering/
│   ├── Python/
│   ├── PostgreSQL/
│   ├── System-Design/
│   ├── Backend-Development/
│   └── Best-Practices/
├── Real-World-Experience/
│   ├── Debugging/
│   ├── Performance/
│   └── Lessons-Learned/
├── Odoo-Development/
│   ├── Odoo-Architecture/
│   ├── ORM/
│   └── Custom-Development/
├── Projects/
│   ├── Field-Sales-App/
│   ├── AI-Assistant/
│   └── Practical-Experiments/
└── publishing/
    └── linkedin/
```

```mermaid
flowchart LR
  learn[Learn] --> experiment[Experiment]
  experiment --> github[Document on GitHub]
  github --> linkedin[Publish on LinkedIn]
  linkedin --> feedback[Collect feedback]
  feedback --> revise[Revise the article]
  revise --> github
```

One technical topic can produce three artifacts:

1. A detailed GitHub article.
2. A shorter LinkedIn post that points back to the article.
3. A code example or mini-project when the idea needs to be run.

Publishing target: three LinkedIn posts a week, each grounded in something already written or built in this repository.

## How every article is written

1. **Introduction** — what the topic is.
2. **Why it matters** — why a developer should understand it.
3. **How it works** — the technical explanation.
4. **Practical example** — code, a setup, or a concrete use case.
5. **Real-world application** — where it shows up in actual systems.
6. **Key takeaways** — what I learned.
7. **References** — official documentation and primary sources.

Articles are Markdown. Diagrams use [Mermaid](https://mermaid.js.org/). Examples use Python when the idea can be shown in code. The writing stays accurate, and readable for someone who already builds software and is new to that specific topic.

Every article is original writing, checked against official documentation. I describe what I implemented, what I observed, and what I would decide in a design review.

## Opening articles

These five open the hub. Each one is researched, tried, and written on its own before the next one starts.

| Article | Area | Home |
| --- | --- | --- |
| AI Agents vs Traditional Automation | AI in Practical Development | [AI / AI Agents](AI/AI-Agents/README.md) |
| Understanding LLMs: A Developer's Perspective | AI Learning Journal | [AI / LLM Fundamentals](AI/LLM-Fundamentals/README.md) |
| What Is RAG and Why Does It Matter? | Engineering Concepts Simplified | [AI / RAG](AI/RAG/README.md) |
| MCP Explained for Software Engineers | Engineering Concepts Simplified | [AI / MCP](AI/MCP/README.md) |
| How AI Is Changing the Way We Build Software | Developer Growth & Experience | [AI](AI/README.md) |

Status for all five: **planned**.

## How to read this repository

Open the folder for the subject you care about. Each folder README says what belongs there and lists articles as they are added. The [index](INDEX.md) is the full catalog.

Code samples are starting points. Read the assumptions in the article before using a snippet in a service. Keep API keys in environment variables. Keep customer data and employer-confidential code out of examples.

## Stack these notes assume

- Python 3.12+ — [Python documentation](https://docs.python.org/3/)
- PostgreSQL, when the topic is data — [PostgreSQL documentation](https://www.postgresql.org/docs/)
- Odoo, when the topic is business-application development — [Odoo documentation](https://www.odoo.com/documentation/latest/)
- Vendor docs for the AI API or protocol in use, including the [Model Context Protocol](https://modelcontextprotocol.io/)

I work mainly as a Python and Odoo developer, and I use that day-to-day context when an example needs a realistic system boundary.

## Website

The same articles are published as a site at <https://tushar-raval2782.github.io/engineering-ai-knowledge/>. Pictures belong in [assets/images](assets/images/README.md). A relative image path works on GitHub and on the site.

## Current status

The first real write-up is a draft from the field sales app: [What a Field Sales Phone Has to Do That the ERP Does Not](Real-World-Experience/Lessons-Learned/field-sales-phone-and-the-erp.md). The follow-up draft is [One Shop, One Customer on the Village Route](Real-World-Experience/Lessons-Learned/field-sales-one-shop-one-customer.md). The two LinkedIn posts already published about that app, and the third draft, are under [publishing/linkedin](publishing/linkedin/README.md). The five AI articles are still planned.
