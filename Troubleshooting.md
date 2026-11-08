# Troubleshooting

Common failure modes and fixes, compiled from engine mechanics. First step for
anything odd: run the diagnostic.

```bash
extra doctor
```

## Clicks land in the wrong place

- **Cause:** display scaling the app doesn't expect. Extra normalizes via
  PerMonitorV2 (`core/geometry.py`) — raw-coordinate tools (`pyautogui`) do not.
- **Fix:** never hand-compute pixels; use `extra_click` / `extra_click_element`,
  or pass `normalized: true` (`[0,1000]` space). For multi-monitor setups set
  `monitor_index` explicitly.

## Action had no effect / STALL_DETECTED

- **Cause:** the 2-strike stall breaker saw zero visual delta twice and halted to
  save your tokens. Common triggers: window not focused, app still loading, modal
  blocking input.
- **Fix:** `extra_focus_window` first; add `extra_soul_wait` (settle gate) after
  slow transitions; raise `timeout_sec` for heavy apps. Don't disable the breaker —
  raise timeouts instead.

## Agent acts on the wrong window

- **Cause:** focus race — input landed before the target window activated.
- **Fix:** always `extra_focus_window` (by `hwnd` when titles are ambiguous) before
  input sequences, and prefer `extra_batch_actions` with `auto_settle` for atomicity.

## macOS permission prompts / blank capture

- **Cause:** missing Screen Recording or Accessibility approval (TCC).
- **Fix:** `extra permissions` → `check`, then `open` to jump to System Settings.
  Re-run `extra doctor` after granting.

## Live browser attach fails (no endpoint)

- **Cause:** `extra_browser(target="live")` / `extra_form_fill` need a debuggable
  Edge/Chrome on the CDP port (default `9222`).
- **Fix:** relaunch the browser with remote debugging enabled (the tool error tells
  you how); or stay on `target="sandbox"` (default) to avoid live tabs entirely.
  Live-browser features need `pip install "extra-desktop[livebrowser]"`.

## Defender / SmartScreen warnings (Windows)

- **Cause:** almost always a stale download or a different vendor's tool — Extra
  ships zero unverified binaries (ADR-002) and calls system DLLs via `ctypes`.
- **Fix:** reinstall from the official one-liner, verify the repo URL is
  `github.com/AIYantra/extra`, and report any genuine flag as a security issue
  per `SECURITY.md`.

## Emergency stop

Move the mouse to the top-left corner `(0, 0)` or hit **`Ctrl+Alt+Shift+Q`**.

Still stuck? Check [[FAQ]], then open an issue at
[github.com/AIYantra/extra/issues](https://github.com/AIYantra/extra/issues)
with your `extra doctor` output.
