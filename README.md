# Productstack — Claude Code plugin

The official [Productstack](https://productstack.io) plugin for Claude Code (and
any MCP client). Create and update roadmap cards, ideas, changelog entries,
knowledge-base articles, internal docs, and OKRs from your terminal — you sign in
once via your browser, no API key.

## Install

```
/plugin marketplace add productstackhq/plugin
/plugin install productstack@productstack
```

See [`plugin/README.md`](plugin/README.md) for usage.

This repo contains only the plugin manifest and slash-command prompts — no
application code. All operations run against the Productstack API and are scoped
to your authenticated workspace.
