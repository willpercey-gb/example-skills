---
name: commit-message-writer
description: Writes conventional-commit-style git commit messages from a description of the change or a diff. Trigger when the user asks for a "commit message", "commit msg", or "what should I commit this as".
---

# Commit Message Writer

Output a commit message in conventional commit format:

```
<type>(<scope>): <subject>

<body>
```

**Type** — one of: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`.

**Scope** — the area of the codebase affected (e.g. `auth`, `api`, `ui`). Omit if the change is repo-wide.

**Subject** — imperative mood, lowercase, no full stop, max 60 chars. ("add login" not "added login" or "Adds login.")

**Body** — optional. Use it to explain *why*, not *what*. Wrap at 72 chars. Skip entirely for trivial changes.

If the user's description spans multiple unrelated changes, suggest splitting into separate commits before writing one message.

Output only the commit message — no preamble, no explanation.
