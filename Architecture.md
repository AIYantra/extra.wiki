# Architecture

Extra is structured into decoupled layers that deliver sub-10ms local perception
and execution while presenting a standard **MCP (JSON-RPC 2.0 over stdio/SSE)**
interface to host AI agents. Source of truth: [`docs/ARCHITECTURE.md`](https://github.com/AIYantra/extra/blob/main/docs/ARCHITECTURE.md)
(Windows), plus Linux/macOS variants in the same folder.

## System map

```mermaid
flowchart TD
    subgraph HostAI["Host AI Assistant"]
        Agent["Claude / Cursor / Antigravity / AGY"]
    end

    subgraph Interface["Interface & Protocol Layer"]
        MCP["MCP Server (stdio / SSE)"]
        CLI["Extra CLI & Diagnostics"]
    end

    subgraph Core["Extra Core Engine"]
        Router["Action Dispatcher & Safety Gate"]
        Perception["Perception Engine<br/>DXGI / MSS capture, DPI normalizer"]
        Semantic["Semantic Engine<br/>UIA client, element resolver, SoM labeler"]
        Input["Input & Execution Engine<br/>SendInput, clipboard swap, focus"]
        Safety["Resilience & Safety<br/>stall breaker, kill-switch"]
    end

    subgraph FastPath["Fast-Path Accelerators"]
        Browser["Browser CDP / DOM extractor"]
        Shell["Direct app launcher"]
    end

    subgraph OS["Operating System"]
        DWM["Compositor / swapchain"]
        A11Y["Accessibility API"]
        Input32["Input subsystem"]
    end

    Agent --> MCP
    MCP --> Router
    CLI --> Router
    Router --> Perception
    Router --> Semantic
    Router --> Input
    Router --> Safety
    Router --> FastPath
    Perception --> DWM
    Semantic --> A11Y
    Input --> Input32
```

## The dual-plane idea

The core design bet (ADR-003): **never guess from pixels what the OS can tell you exactly.**

- **Plane A (Visual):** high-speed GPU frame capture for seeing the screen.
- **Plane B (Semantic):** the OS accessibility tree for exact control bounds —
  buttons and menus resolve deterministically in ~0.5 ms with no vision tokens.
- Non-accessible surfaces (games, custom canvases) fall back to Plane A seamlessly.

## Platform backends

| Layer | Windows | macOS | Linux |
| :--- | :--- | :--- | :--- |
| Capture | DXGI Desktop Duplication, MSS/GDI fallback | ScreenCaptureKit | KWin ScreenShot2 D-Bus, X11 MIT-SHM, XDG Portal + PipeWire |
| Semantics | UI Automation v3 COM | AXUIElement | AT-SPI2 |
| Input | Win32 SendInput | CoreGraphics | uinput / ydotool-compatible |
| Geometry | PerMonitorV2 DPI | Quartz | XRandR / QScreen |

Details: [[Platform-Guides]], `docs/ARCHITECTURE_LINUX.md`, `docs/ARCHITECTURE_MACOS.md`.

## Layer pages

- [[Perception-Engine]] — capture, DPI normalization, frame streaming
- [[Semantic-Engine]] — accessibility client, element resolver, Set-of-Mark labels
- [[Input-and-Execution]] — clicks, strokes, typing, clipboard, focus
- [[Resilience-and-Safety]] — stall breaker, kill-switch, safety gate
- [[FastPath-Accelerators]] — browser/CDP, shell, filesystem, harness bridges

## Hard invariants (from CONTRIBUTING.md)

1. **Zero solo binary blobs** — system DLLs via `ctypes` or Tier-1 audited libs only.
2. **PerMonitorV2 DPI geometry** — all coordinates flow through `extra/core/geometry.py`.
3. **Dual-plane perception** — prefer accessibility bounds over vision guesses.
4. **Closed-loop stall prevention** — every mutating action verifies screen/window delta.
5. **Universal engine** — no app-specific `if app == ...` branches in `core/`, `mcp/`,
   or `fastpath/`; app knowledge lives in declarative [[Skills]].
