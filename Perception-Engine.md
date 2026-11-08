# Perception Engine

Plane A of the dual-plane design: how Extra **sees** your screen in milliseconds.
Code: `src/extra/core/capture.py`, `src/extra/core/geometry.py`.

## The problem

Legacy automation grabs the screen in 150–300 ms and blurs text; cloud vision
agents add another 80–150 ms per step plus a full image payload in tokens.
Slow, expensive, and laggy.

## The approach

Capture straight from the OS compositor / GPU swapchain, then normalize every
pixel through one DPI-aware geometry engine:

| Platform | Primary (< 5 ms) | Fallback |
| :--- | :--- | :--- |
| Windows | DXGI Desktop Duplication | MSS/GDI |
| macOS | ScreenCaptureKit | — |
| Linux | KWin ScreenShot2 D-Bus / X11 MIT-SHM | XDG Portal + PipeWire |

**DPI normalization (ADR-004):** the process declares PerMonitorV2 awareness and
`geometry.py` owns every transform between physical pixels, normalized
`[0, 1000]` coordinates, and multi-monitor offsets — clicks land on the exact
pixel at 125%/150%/200% scaling.

## What your AI calls

- `extra_screenshot` — capture a frame (`monitor_index`, `crop_box`,
  `annotate_ui` for Set-of-Mark badges, `include_base64`, `auto_distill`).
  High-res frames in < 25 ms end-to-end per README.
- `extra_translate_screen` — screen → structured markdown with coordinates
  (`format`, `include_coordinates`, `force_vision` to skip semantics).

## Trade-offs

- DXGI-class capture is blazing but **compositor-specific** — hence one backend
  per OS instead of a single cross-platform grabber.
- `auto_distill` shrinks vision payloads to save tokens, at the cost of raw pixels
  the model never sees. Disable it (`include_base64: true`) when pixel fidelity matters.

Related: [[Semantic-Engine]] (Plane B), [[Architecture]], [[MCP-Tools-Reference]].
