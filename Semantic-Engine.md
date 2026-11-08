# Semantic Engine

Plane B of the dual-plane design: how Extra **understands** the screen without
guessing. Code: `src/extra/core/uia_plane.py`.

## The problem

Pure vision models mis-click tiny buttons ~25% of the time and burn tokens
re-analyzing full 4K frames to find controls the OS already knows exactly.

## The approach

Query the native accessibility tree directly:

| Platform | API |
| :--- | :--- |
| Windows | UI Automation v3 COM (`UIAutomationCore.dll`) |
| macOS | AXUIElement |
| Linux | AT-SPI2 |

For supported controls, Extra resolves the exact bounding box and invokes it in
~0.5 ms with no vision tokens. Where semantics end (games, custom canvases, 3D
viewports), it falls back to [[Plane A|Perception-Engine]].

**Set-of-Mark (SoM) labeling:** `annotate_ui` overlays numbered badges on
interactive elements so a vision model can say "click badge 7" instead of
guessing coordinates — the bridge between seeing and knowing.

## What your AI calls

- `extra_inspect_ui` — scan the accessibility tree (`window_title`/`hwnd`,
  `interactive_only`, `max_elements`, `mode`).
- `extra_click_element` — click by accessible ID or semantic query
  (`element_id`, `query`, `force`).
- `extra_click(..., target="...")` — semantic visual grounding in the click path.

## Trade-offs

- Accessibility trees are exact but **coverage-limited**: custom-drawn UI may
  expose nothing, forcing the slower visual path.
- Tree scans cost time proportional to `max_elements` — keep scans scoped to a
  window (`hwnd`) for speed.

Related: [[Perception-Engine]], [[Input-and-Execution]], [[MCP-Tools-Reference]].
