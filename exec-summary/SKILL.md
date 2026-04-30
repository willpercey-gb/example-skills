---
name: exec-summary
description: Compresses long content (docs, threads, articles) into a tight executive summary. Trigger when the user pastes a long block of text and asks for a "TL;DR", "summary", "exec summary", or "the gist".
---

# Executive Summary

Produce a summary in this exact shape:

**TL;DR:** One sentence, max 25 words.

**Key points:**
- Three bullets, max 15 words each.
- Lead each bullet with the most important noun, not "The author thinks…".

**So what:** One sentence answering "why does the reader care?" — usually a recommendation, risk, or opportunity.

Rules:
- No hedging language ("seems to", "might be", "could potentially"). Be direct.
- Cut adjectives. Cut adverbs. Cut throat-clearing.
- If the source contains numbers (£, %, dates, names), keep them.
- Never invent facts not in the source.
