# Overview

## The problem

Today's AI assistants write brilliant essays and code, but they are trapped inside
a chat window. When you need one to click a button, open an app, organize files,
or enter data into a spreadsheet, it can only give you text instructions.

## The solution

**Extra gives your AI hands and eyes on Linux, macOS, and Windows.** It is an
open-source Computer Use protocol plus an MCP server that bridges LLMs —
ChatGPT, Claude, Cursor, Gemini, Antigravity, AGY — directly to a physical desktop.

Instead of fragile vision-only screenshot loops, Extra combines:

- **Native OS accessibility trees** — exact buttons, menus, and fields (no guessing)
- **Sub-3ms GPU frame capture** — instant screen vision without lagging your PC
- **Hardware input injection** — pixel-perfect clicks and instant typing

Result: up to **225× lower token costs** than cloud vision loops, 100% local and private.

## What an AI can do with Extra

- 📊 **Spreadsheets & data:** *"Open Excel/Calc, total revenue from the invoice CSVs in Downloads, and chart it."*
- 🗂️ **File cleanup:** *"Move screenshots to Pictures, PDFs to Documents, delete empty folders."*
- 🌐 **Web research:** *"Find the top 5 Tokyo flights under $800 and note flight numbers and dates."*
- ⚙️ **System admin:** *"Check system updates and verify service health."*
- 🎵 **App control:** *"Launch Spotify/VLC, search low-fi focus beats, play."*

## Key numbers (v0.3.5, as reported in the README)

| Metric | PyAutoGUI scripts | Cloud vision | **Extra** |
| :--- | :--- | :--- | :--- |
| Screen grab | 150–300 ms | 80–150 ms | **1.8–3.2 ms (DXGI)** |
| Typing 100 chars | 2.5–5 s | 1–2 s | **< 0.005 s (Win32)** |
| Click accuracy | ~60% | ~82% | **99.4% (native UIA)** |
| Multi-monitor DPI | broken at 125%/150% | manual | **automatic (PerMonitorV2)** |
| AI token cost | high | high | **70% lower (element tree)** |
| Stall prevention | none | basic timeout | **visual-delta detection** |

## No compromises

- **No browser extensions.** **No cloud servers watching your screen.**
- **100% open source (MIT), local, and private.**
- **Enterprise-clean:** no unverified binary blobs — OS calls go straight to
  system DLLs via `ctypes`, plus Tier-1 packages only (`mcp`, `playwright`, `pillow`, `pywin32`).

## Next steps

- Install it: [[Getting-Started]]
- How it works: [[Architecture]]
- Every tool your AI gets: [[MCP-Tools-Reference]]
- Questions: [[FAQ]]
