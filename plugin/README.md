# Productstack for Claude Code

Talk to your Productstack workspace from Claude Code — create, read, update, and
delete roadmap cards, ideas, changelog entries, KB articles, internal docs, and
OKRs, right where you're building. The codebase context comes free from Claude
already running in your repo; this plugin only talks to Productstack (no GitHub
access).

## Install (sign in once, no token, no setup)

```
/plugin marketplace add productstackhq/plugin
/plugin install productstack@productstack
```

The first time a tool runs, Claude Code opens your browser to **sign in and
authorize your workspace** — that's it. No API key, no env vars. It connects to
the primary workspace on your account.

Run `/productstack:status` to confirm you're connected.

## Slash commands

- `/productstack:status` — show the connected workspace + its objectives, columns, categories
- `/productstack:ship <what shipped>` — move the card to Shipped and draft a changelog entry
- `/productstack:changelog-from-diff` — draft a changelog entry from the current git diff
- `/productstack:kb-article <file or topic>` — write a KB article from code/docs

## Or just talk to it

- *"Add a roadmap card 'Passkey login' linked to the retention objective."*
- *"Create an idea from this bug report and mark it 'planned'."*
- *"Turn `docs/webhooks.md` into a published KB article."*
- *"Draft a Q3 objective with 3 key results from our roadmap."*
- *"Move the 'Billing v2' card to In progress."*

## Tools

Full CRUD across every content type, over one OAuth connection.

Read: `whoami`, `list_workspaces`, `get_context`, `list`, `get`.
Create: `create_roadmap_card`, `create_idea`, `create_kb_article`,
`create_changelog_release`, `create_objective`, `create_document`.
Update: `update_roadmap_card`, `update_idea`, `update_article`,
`update_release`, `update_document`, `update_objective`.
Delete: `delete` (archives roadmap cards; permanently removes other types).
Workspace: `set_workspace` (switch which workspace this connection targets).
