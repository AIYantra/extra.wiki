# Input and Execution

How Extra **acts**: clicks, strokes, typing, hotkeys, focus, and layouts.
Code: `src/extra/core/input_engine.py`, `focus.py`, `motion/`, `subtask.py`.

## The problem

Scripted input (`pyautogui`-style) misses by 20–50% under display scaling, drops
characters when typing fast, and can't target windows reliably across threads.

## The approach

- **Hardware event injection** — Win32 `SendInput` (scancodes + `VK_PACKET`),
  CoreGraphics, uinput: real OS-level events, zero coordinate drift.
- **Instant typing** — Unicode packet injection types 500 chars in < 5 ms, full
  emoji/i18n; `use_clipboard` swaps large pastes atomically; `html` pastes rich text.
- **Human-like motion** — `core/motion` flies the cursor on Bezier curves
  (`human_like`, `speed`, `style`) so motion-triggered UI behaves naturally.
- **Focus enforcement** — `AttachThreadInput` guarantees the target window is
  actually active before input lands (`focus.py`).
- **Atomic batches** — `extra_batch_actions` runs hardware + SOUL reflex actions
  (`eval`, `assert`, `wait_for_state`) with settle confirmation.

## What your AI calls

| Tool | Purpose |
| :--- | :--- |
| `extra_click` | Click at coords or `target=` with DPI accuracy, profiles, canvas-relative mode |
| `extra_mouse_move` | Cursor flight (Bezier, speed, normalized coords) |
| `extra_drag` | Drag-and-drop between coordinates |
| `extra_stroke` | Fluid brush splines through waypoints (Catmull-Rom smoothing) |
| `extra_type` | Instant text injection (`press_enter`, `use_clipboard`, `html`) |
| `extra_hotkey` | Shortcuts (`Ctrl+C`, `Win+E`, …) |
| `extra_scroll` | Wheel scrolling, both axes |
| `extra_focus_window` | Bring a window forward by title or handle |
| `extra_snap_layout` | Dock windows side-by-side/split in < 15 ms |
| `extra_confirm_modal` | Drive modal dialogs (`send`/dismiss, button query) |
| `extra_batch_actions` | Atomic action lists with auto-settle and distill |
| `extra_subtask_run` | Intent + actions with expected/unwanted element guards and timeout |

## Trade-offs

- `human_like` motion is slower than instant jumps — use it only where UI needs it.
- Clipboard injection is fastest for bulk text but **borrows the clipboard**;
  the atomic swap restores it, yet a crash mid-swap can clobber user content.

Related: [[Resilience-and-Safety]], [[Semantic-Engine]], [[MCP-Tools-Reference]].
