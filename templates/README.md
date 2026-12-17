# Article template

Copy [article-template.md](article-template.md) into the subject folder when a topic is ready to draft. Rename the copy to a kebab-case slug:

```text
AI/AI-Agents/ai-agents-vs-traditional-automation.md
```

The date stays in the front matter. It does not go in the filename.

## Before creating the file

1. Read the official documentation for the topic.
2. Run a small example, or write down a real incident you can share publicly.
3. Confirm the article teaches one idea. Link a related article instead of widening the scope.

## While drafting

Keep the seven sections from the template, in that order. Delete the HTML comments before the article is published. Use Python for examples when the idea can be shown in code. Use a Mermaid diagram when a relationship is easier to see than to read. Put photographs and exported diagrams in [assets/images](../assets/images/README.md) and embed them with a relative path.

Set `content_category` to one of:

- AI Learning Journal
- Real-World Software Engineering
- Engineering Concepts Simplified
- AI in Practical Development
- Developer Growth & Experience

## When the article is ready

1. Set `status` to `published` and update the `updated` date.
2. Add the article to [INDEX.md](../INDEX.md) and to the folder README.
3. Draft the LinkedIn post separately, using [publishing/linkedin/README.md](../publishing/linkedin/README.md).
4. Check that the article contains no secrets, customer data, live shop details, or employer-confidential code.
5. Confirm every image path points at a file in `assets/images/`.

Leave `status: draft` until those steps are done.
