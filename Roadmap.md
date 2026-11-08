# Roadmap

## Where we are (v0.3.5, Nov 2026)

The in-repo `docs/ROADMAP.md` was the original 24-hour launch checklist
(foundation → core engine → protocol → installer → launch assets) — long since
executed. Since then, Extra shipped cross-platform backends (Linux/macOS),
Project SOUL reflexes, episodic memory, skill self-evolution, and the 41-tool
MCP suite.

Latest release highlights (from `RELEASE_NOTES.md`):

- **v0.3.5** — Cloudflare Worker MCP stream fixes (RFC 9728 auth), OpenAI
  `destructiveHint` compliance, zero-setup reviewer sandbox, 1-turn
  `extra_form_fill` + live-tab `extra_browser` over CDP, fast click profile.
- **v0.3.4** — see `RELEASE_NOTES.md` in the repo for the full history.

## How direction is set

There is no fixed public milestone calendar in the repo. Direction comes from:

1. `RELEASE_NOTES.md` + [GitHub Releases](https://github.com/AIYantra/extra/releases)
2. Open [issues](https://github.com/AIYantra/extra/issues) (bugs + feature votes)
3. The yantraOS ecosystem plan at [yantraos.com](https://yantraos.com)

## Recurring investment themes

These recur across recent releases and are safe to expect more of:

- **Speed:** sub-millisecond action paths, settle gating, fast profiles
- **Token efficiency:** distill pipelines, element-tree-first perception
- **Coverage:** more platforms, more app skills, more CLI harnesses
- **Trust:** enterprise-clean deps, verification tools (`extra_verify_state`,
  `extra_verify_lineage`), compliance metadata

Maintainers: keep this page synced on every minor release (release-lead checklist).

Related: [[Memory-and-Evolution]] (how we got here), [[Contributing]] (shape what's next).
