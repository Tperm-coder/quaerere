---
name: summarize-session
description: Summarize the current conversation in-chat (not saved to disk) so the user can decide what to do with it. Use when the user says "summarize", "summarize session", or "/summarize-session". Output is terminal-only unless the user then asks to save.
---

# summarize-session

Give a fast, scannable summary of the current conversation. **Do not write any files** — this is a read-only recap to help the user decide next steps (save, graduate, discard, keep going).

## Output format (in chat, concise)

- **TL;DR** — 1–2 sentences.
- **Key threads** — 3–6 bullets, the substance of what was discussed.
- **Decisions reached** — bullets, or "none yet".
- **Open / undecided** — bullets.
- **Suggested next step** — one line (e.g. "save-session", "graduate X to philosophy", "keep exploring Y").

## Rules

- No preamble, no restating the request. Lead with the TL;DR.
- Don't inflate: if little was decided, say so.
- If the user asks to persist it afterward, hand off to `save-session`.
