# Getting Started

From zero to an AI that can use your desktop in under 10 seconds. Pick one install path.

## Prerequisites

- Windows 10/11 64-bit, macOS 12.3+, or Linux (Wayland/X11: Arch, Ubuntu, Debian, Fedora)
- One AI client: Cursor, Claude Desktop, Windsurf, Claude Code, or Antigravity

## Option A: 1-click Cursor install (no terminal)

👉 **[Add Extra to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=extra&config=eyJjb21tYW5kIjoidXZ4IiwiYXJncyI6WyJleHRyYS1kZXNrdG9wIl19)**

Cursor asks *"Install MCP Server 'extra' with command 'uvx extra-desktop'?"* — click **Install**. Done.

## Option B: Automated one-liner (all clients at once)

Configures Cursor, Claude Desktop, Windsurf, Claude Code, and Antigravity with zero JSON editing:

```powershell
# Windows PowerShell
irm https://extra.yantraos.com/install.ps1 | iex
```

```bash
# macOS / Linux
curl -fsSL https://extra.yantraos.com/install.sh | bash
```

The installer verifies your OS/architecture, provisions an isolated Python runtime
(`~/.extra/venv`) in under 3 seconds, wires every detected AI client, and runs the
health diagnostic (`extra doctor`).

## Option C: Zero-install runner

```bash
uvx extra-desktop run          # via Astral uv (sub-second cold start)
npx -y @yantraos/extra-desktop # via Node
```

## Option D: Developer git clone

```bash
# Linux / macOS
git clone https://github.com/AIYantra/extra.git ~/.extra/app
cd ~/.extra/app && ./install.sh

# Windows
git clone https://github.com/AIYantra/extra.git "$HOME\.extra\app"
cd "$HOME\.extra\app" ; .\install.ps1
```

## Verify: your first 3 missions

Paste any of these into your AI to confirm its hands and eyes:

1. 🪄 *"Snap my active window to the left, open Notepad on the right, and write a haiku about autonomous desktop agents."*
2. 🧮 *"Open Calculator, calculate 245.12 * 3.14159, and tell me the result."*
3. 📁 *"Inspect my Desktop, find all screenshot files, and organize them into a clean Screenshots folder."*

**Success looks like:** windows visibly move, apps open on your screen, and the AI
reports results. A screen-edge pulse + cursor halo marks active Extra sessions.

## If something fails

- Run the diagnostic: `extra doctor`
- macOS permission prompts: `extra permissions`
- More: [[Troubleshooting]] and [[FAQ]]

## Next steps

- What your AI can now call: [[MCP-Tools-Reference]]
- OS-specific notes: [[Platform-Guides]]
- Teach it your apps: [[Skills]]
