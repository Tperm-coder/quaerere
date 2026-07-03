---
name: save-session
description: Save the current conversation as a structured markdown file in brainstorming/sessions/. Use when the user says "save", "save session", or "/save-session". Captures title, abstract, problem, discussion headlines, and decisions for future sessions/LLMs to resume from.
---

# save-session

Persist the current brainstorming conversation into `brainstorming/sessions/` so a future session or LLM can resume with full context.

## Steps

1. **Derive a slug + date.** Filename: `brainstorming/sessions/YYYY-MM-DD-<kebab-slug>.md`. Use today's date. If a file for the same topic already exists today, append `-2`, `-3`, etc. — never overwrite silently.
2. **Fill `TEMPLATE.md`** (in this skill dir) from the conversation. Every section is required; write "n/a" only if genuinely empty.
3. **Be concise.** Bullets over prose. Capture the *reasoning and decisions*, not a transcript. A reader should grasp the session in under 2 minutes.
4. **Flag graduation candidates.** If any conclusion is solid enough to become a contract item, note it under Decisions with `→ candidate for philosophy/`. Do NOT write to `philosophy/` unless the user explicitly agreed.
5. **Report back** one line: path written + one-sentence summary.

## Rules

- Never invent conclusions that weren't reached. Unresolved threads go under **Open Questions**.
- Preserve any external links/papers cited during the session under **References**.
- Keep frontmatter machine-parseable (valid YAML).
