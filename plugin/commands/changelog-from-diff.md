---
description: Draft a Productstack changelog entry from the current git diff.
---

Look at the recent changes: run `git diff` (staged + unstaged), and if the tree
is clean fall back to `git log -p -1` for the last commit.

Summarise what changed **for an end user** (benefits and behaviour, not
implementation detail), then call `productstack_create_changelog_release` with:

- a short, benefit-oriented `title`
- a one-line `summary`
- `bodyMarkdown` release notes as bullet points
- a suitable `category` (feature | improvement | fix | announcement)

Leave it as a **draft** (`publish: false`) unless I explicitly say to publish.
Then show me the created entry and its status.
