---
title: quaerere
tags: [moc, home]
---

# quaerere

Building a generic search engine from scratch — one that treats a query like a **prompt**: the user types whatever's on their mind, the engine owns intent understanding, retrieval orchestration, reranking, and event understanding. Retrieval backends (Elasticsearch, Vespa, vector DBs) are *dependencies*, not the product. Culture-, dialect-, and trend-aware by design.

## Repo layout

| Folder | Purpose |
|---|---|
| [[brainstorming/README\|brainstorming]] | Raw ideas, exploration, saved sessions. Nothing here is binding. |
| [[philosophy/README\|philosophy]] | Agreed concepts, principles, decisions. The **contract** — source of truth. |
| [[references/README\|references]] | External knowledge: [[references/techniques/README\|techniques]], [[references/companies/README\|companies]], [[references/learning/README\|learning]]. |
| `.claude/skills/` | Session skills (`save-session`, `summarize-session`, more later). Tooling, not vault content. |

## Workflow

1. Brainstorm → saved to `brainstorming/sessions/` via the **save-session** skill.
2. Once an idea is agreed, it graduates into [[philosophy/README|philosophy]] as a principle or decision.
3. [[philosophy/README|philosophy]] overrides [[brainstorming/README|brainstorming]] whenever they conflict.

## This is an Obsidian vault

Open the repo folder as a vault. Conventions (enforced on every `.md`):
- **Wikilinks** `[[note]]` / `[[note\|alias]]` for internal references — never bare paths.
- **Tags** in YAML frontmatter (`tags: [...]`); nested tags like `#company/doordash`, `#layer/retrieve`.
- **References** section at the bottom of every note with source links / official docs.
- **Folder notes**: a folder's overview lives in `<foldername>.md` inside it (MOC style).
- `.obsidian/` holds vault config (graph, backlinks, tags pane enabled).

## References
- Concept map starts at [[references/techniques/README|techniques]] and [[references/companies/README|companies]].
