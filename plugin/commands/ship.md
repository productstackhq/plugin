---
description: Log shipped work — move its roadmap card to Shipped and draft a changelog entry.
argument-hint: [what shipped]
---

I just shipped: $ARGUMENTS

1. Call `productstack_get_context` for the roadmap columns, and
   `productstack_list` (type `cards`) to find a matching card.
2. If a matching card exists, move it to the "Shipped" (done) column with
   `productstack_update_roadmap_card`.
3. Draft a changelog entry with `productstack_create_changelog_release`
   summarising it (leave it a draft unless I say to publish).

Report exactly what you created or changed.
