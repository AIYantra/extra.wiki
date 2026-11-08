# Resilience and Safety

What stops Extra from looping forever or doing the wrong thing.
Code: `src/extra/core/stall_breaker.py`, `indicators.py`, `soul/`, `mode.py`.

## The problem

The costliest bug in autonomous computer use: an action fails silently, the agent
retries, nothing changes, and tokens burn in an infinite loop. Worse, a runaway
agent with no stop button.

## The approach

- **2-strike stall breaker (ADR-005):** hash the target region before/after each
  mutating action. Two consecutive actions with zero visual delta and no window
  change → halt with `STALL_DETECTED` and report, instead of retrying blindly.
- **SOUL reflex layer (`core/soul`, `extra_soul_wait`):** sub-15ms visual-settle
  gating — actions wait for the screen to actually settle before the next step,
  killing the classic "clicked too early" race.
- **Kill-switches:** screen-corner fail-safe `(0, 0)` plus global panic hotkey
  **`Ctrl+Alt+Shift+Q`**.
- **Speed modes:** `extra mode` / `extra_set_mode` — `turbo`, `balanced`, `smart`
  trade raw speed for verification strictness.
- **Ambient indicators:** `extra_task_start` / `extra_task_complete` /
  `extra_indicate_status` drive the screen-edge pulse, cursor halo, and chime so a
  human always knows when an agent is active.

## What your AI calls

| Tool | Purpose |
| :--- | :--- |
| `extra_soul_wait` | Wait for `settled` (or condition) with timeout + poll interval |
| `extra_set_mode` | Switch automation speed/verification mode |
| `extra_task_start` / `extra_task_complete` | Session brackets: halo on, summary + chime on completion |
| `extra_indicate_status` | Manual `active`/`complete`/`idle` indicator + message |
| `extra_stats` | Impact metrics: time, tokens, cost saved |
| `extra_verify_state` | Assert end-state (tabs, slides, words, cells, claims) — anti-hallucination check |

## Trade-offs

- Strict settle-waiting adds milliseconds per step; `turbo` skips some of it.
- `STALL_DETECTED` is conservative by design: genuinely slow apps (large file
  renders) can trip it — raise timeouts rather than disabling the breaker.

Related: [[Input-and-Execution]], [[Troubleshooting]], [[MCP-Tools-Reference]].
