# FAQ

## Is Extra really 100% local and private?

Yes. The engine runs entirely on your machine — screenshots, keystrokes, and
accessibility data never leave it. The only network traffic is your own AI
assistant's normal API calls.

## Which AI assistants work with Extra?

Any MCP-compatible client: Cursor, Claude Desktop, Claude Code, Windsurf,
Antigravity, AGY, ChatGPT (via SSE/serve mode), Gemini clients with MCP support.
The one-liner installer wires all detected clients automatically.

## Which platforms are supported?

Windows 10/11 (x64/ARM64), macOS 12.3+ (Apple Silicon/Intel), Linux kernel 6.x+
(x86_64/ARM64: Arch/yantraOS, Ubuntu, Debian, Fedora; KDE, GNOME, wlroots, X11).
Details: [[Platform-Guides]].

## How is this different from cloud vision agents?

Cloud agents screenshot your screen to a server and guess coordinates (~82%
click accuracy, high token cost). Extra queries the OS accessibility tree for
exact controls (~0.5 ms, 99.4% accuracy per README) and captures frames locally
in ~2–3 ms — ~70% fewer tokens, nothing uploaded.

## How many tools does my AI get?

**41 native MCP tools** in v0.3.5 — perception, input, windows, browser, files,
memory, skills, planning, and safety. (The README table saying "20" is outdated;
see [[MCP-Tools-Reference]] for the code-accurate list.)

## What does it cost?

Extra itself is free and MIT-licensed. You pay only your AI provider's normal
usage — and Extra's element-tree + distill design cuts those tokens substantially.

## Can it automate my niche app / game?

Yes: accessible apps via the semantic engine, custom canvases via visual
grounding + strokes. Teach it once with `extra_scout_app` and it crystallizes a
reusable [[skill|Skills]] via `extra_evolve_skill`.

## What's the kill-switch?

Top-left screen corner `(0, 0)` or **`Ctrl+Alt+Shift+Q`**, plus the automatic
2-strike stall breaker. See [[Resilience-and-Safety]].

## How does Extra relate to yantraOS?

Extra is AIYantra's standalone bridge: the yantraOS computer-use engine packaged
for Windows/macOS/Linux. yantraOS itself is a sovereign Arch-based OS for
bare-metal AI autonomy — see [yantraos.com](https://yantraos.com).

## Where do I ask deeper questions?

- AI-guided docs: [deepwiki.com/AIYantra/extra](https://deepwiki.com/AIYantra/extra)
- Bugs/ideas: [GitHub issues](https://github.com/AIYantra/extra/issues)
