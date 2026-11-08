# Platform Guides

One MCP interface, three native backends. Start with [[Getting-Started]], then
read your OS section here.

## Windows (primary platform)

- **Requirements:** Windows 10/11 64-bit (x64/ARM64).
- **Install:** `irm https://extra.yantraos.com/install.ps1 | iex`
- **Backends:** DXGI capture (+MSS fallback), UI Automation v3, Win32 SendInput,
  PerMonitorV2 DPI.
- **Security:** enterprise-clean by design — no third-party binary blobs, calls go
  to system DLLs via `ctypes`. If SmartScreen/Defender ever flags anything, see
  [[Troubleshooting]].
- **Dev prerequisites:** Python 3.10–3.13 (64-bit), PowerShell 5.1+, Git.

## macOS

- **Requirements:** macOS 12.3+, Apple Silicon or Intel.
- **Install:** `curl -sSL https://extra.yantraos.com/install.sh | bash`
- **Backends:** ScreenCaptureKit, AXUIElement, CoreGraphics, Quartz geometry.
- **Permissions:** macOS will prompt for Screen Recording + Accessibility access.
  Manage them with `extra permissions` (`check`, `open`, `reset`).
- **Full guide:** [`README_MACOS.md`](https://github.com/AIYantra/extra/blob/main/README_MACOS.md)
  and `docs/ARCHITECTURE_MACOS.md`. There is also a `STARTER_PROMPT_MACOS.md`
  your AI can read to self-configure.

## Linux

- **Requirements:** Kernel 6.x+, x86_64 or ARM64. Desktops: KDE Plasma, GNOME,
  wlroots, X11. Distros: Arch / yantraOS, Ubuntu, Debian, Fedora.
- **Install:** `curl -fsSL https://extra.yantraos.com/install.sh | bash`
- **Backends:** KWin ScreenShot2 D-Bus, X11 MIT-SHM (`mss`), XDG ScreenCast Portal
  + PipeWire, AT-SPI2 semantics, uinput-compatible input.
- **Full guide:** [`README_LINUX.md`](https://github.com/AIYantra/extra/blob/main/README_LINUX.md)
  and `docs/ARCHITECTURE_LINUX.md`.

## Backend summary

| Layer | Windows | macOS | Linux |
| :--- | :--- | :--- | :--- |
| Capture | DXGI / MSS | ScreenCaptureKit | KWin D-Bus / SHM / Portal |
| Semantics | UIA v3 COM | AXUIElement | AT-SPI2 |
| Input | SendInput | CoreGraphics | uinput |
| Geometry | PerMonitorV2 | Quartz | XRandR / QScreen |

Related: [[Architecture]], [[Troubleshooting]], [[Getting-Started]].
