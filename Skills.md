# Skills

Skills are how Extra learns **applications** without polluting the engine.
The Universal Engine Invariant forbids app-specific `if app == ...` branches in
`core/`, `mcp/`, and `fastpath/` — all app knowledge lives in declarative skill
playbooks (`SKILL.md`) plus episodic memory.

## Anatomy of a skill

Each skill is a folder with a `SKILL.md` (frontmatter + playbook):

```markdown
---
name: extra-notepad
description: Autonomous automation playbook, zero-stall fast paths, hotkeys, and CLI flags for Notepad.
---

# Notepad Desktop Automation Protocol
> Application Profile: UI framework, installed state, scripting API, agent-native CLI
## 1. Application Architecture & UI Surface
## 2. Zero-Stall Fast Paths (deterministic routes that skip clicking)
## 3. High-Speed Hotkeys Cheat Sheet
```

Shipped examples: `extra-calc`, `extra-google-sheets`, `extra-mspaint`,
`extra-notepad`, `extra-yantra-core`.

## Where skills live

The server scans (see `mcp/server.py` `/api/skills`):

- `~/.extra/skills` — your evolved/curated skills (created by use)
- `~/.agents/skills` — your installed skill packs
- workspace `.agents/skills` — project-shared skills

## The skill lifecycle (self-evolution)

1. **Scout** — `extra_scout_app(app_name)` discovers an app's UI framework,
   hotkeys, and scripting surface, and drafts a playbook.
2. **Use** — the agent works with the playbook; friction and solutions are recorded.
3. **Evolve** — `extra_evolve_skill(...)` crystallizes verified zero-stall fast
   paths into the permanent playbook (`workflow_summary`, `instructions`,
   `friction_points`, `solutions_found`, golden-path flag).
4. **Recall** — `extra_recall_memory(query, app_name)` retrieves past workflows
   and quirks in < 2 ms (KùzuDB + FastEmbed).
5. **Curate** — `extra_curate_skills(sanitize=True)` audits and sanitizes the library.

## Writing a good skill

- Lead with **fast paths** (CLI, file I/O, API, hotkeys) — clicking is the fallback.
- Name exact hotkeys, window titles, and control quirks you verified live.
- Keep engine mechanics out — link the wiki instead of re-explaining DXGI/UIA.

Related: [[Memory-and-Evolution]], [[FastPath-Accelerators]], [[MCP-Tools-Reference]].
