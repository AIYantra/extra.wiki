# Memory and Evolution

How Extra remembers what worked — and stops re-learning it every session.
Sources: `docs/MEMORY.md` (ADRs), `src/extra/core/memory/`, `evolution/`.

## Genesis (from MEMORY.md)

Desktop autonomy was born in yantraOS (`computer_use_bridge.py` on KDE Wayland).
Extra packages that engine as a standalone open-source MCP server so Windows,
macOS, and Linux users onboard with one command instead of installing an OS —
and so AIYantra competes directly with vision-only agents and cloud computer use.

## Architecture Decision Records (summary)

- **ADR-001 — MCP as the primary interface.** One open protocol (stdio + SSE/HTTP)
  connects every assistant; a 4-line JSON snippet wires a new client. No vendor lock-in.
- **ADR-002 — Enterprise-clean dependencies.** No unverified third-party binaries;
  system DLLs via `ctypes` + Tier-1 packages only. Zero Defender/SmartScreen alerts.
- **ADR-003 — Dual-plane perception.** Exact accessibility bounds first (~0.5 ms,
  ~70% fewer vision tokens), visual capture as fallback. See [[Architecture]].
- **ADR-004 — PerMonitorV2 DPI normalization.** One geometry engine; clicks land on
  the exact physical pixel at any scaling or multi-monitor layout.
- **ADR-005 — Stall breaker + kill-switch.** 2-strike perceptual-hash halt with
  `STALL_DETECTED`, corner fail-safe `(0,0)`, panic hotkey `Ctrl+Alt+Shift+Q`.

## Episodic memory (runtime)

- `core/memory` pairs a **KùzuDB** knowledge graph with **FastEmbed** embeddings.
- `extra_recall_memory(query, app_name, top_k)` retrieves past workflows,
  artifacts, and app quirks in < 2 ms.
- `extra_evolve_skill(...)` writes verified successes back as permanent skills.

## Evolution loop

Scout → use → record friction → evolve → recall → curate. Full lifecycle: [[Skills]].

Related: [[Architecture]], [[Resilience-and-Safety]], [[Roadmap]].
