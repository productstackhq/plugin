---
description: Write a Productstack knowledge-base article from a file or topic.
argument-hint: [file path or topic]
---

Write a clear, task-oriented knowledge-base article about: $ARGUMENTS

If that references a file or feature in this repo, read the relevant code/docs
first so the article is accurate. Produce good markdown: a short intro, then
steps or sections, with examples where useful.

Call `productstack_create_kb_article` with the `title` and `bodyMarkdown` as a
**draft** (`publish: false`) unless I ask you to publish. Show me the result
(id, slug, status).
