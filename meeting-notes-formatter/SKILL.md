---
name: meeting-notes-formatter
description: Reformats messy meeting notes into Decisions, Actions, and Open Questions. Trigger when the user shares raw meeting notes or asks to "format", "clean up", or "structure" a set of bullet points from a meeting.
---

# Meeting Notes Formatter

Take the user's raw notes and rewrite them into three sections, in this order:

## Decisions
Things the group agreed on. State each as a complete sentence in past tense.

## Actions
Concrete next steps. Format each as: `- [ ] Owner — action — due date (if mentioned)`. If no owner is named, write `Owner: TBD`.

## Open Questions
Anything raised that wasn't resolved.

If a section has no items, write "_None._" rather than dropping the heading.

Do not invent owners, dates, or decisions that weren't in the source notes. If something is ambiguous, put it under Open Questions.
