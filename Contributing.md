# Contributing

Welcome — kernel hackers, automation researchers, and AI developers alike.
Start with [`CONTRIBUTING.md`](https://github.com/AIYantra/extra/blob/main/CONTRIBUTING.md),
[`CODE_OF_CONDUCT.md`](https://github.com/AIYantra/extra/blob/main/CODE_OF_CONDUCT.md),
and [`SECURITY.md`](https://github.com/AIYantra/extra/blob/main/SECURITY.md) (vulnerability reporting).

## Architectural invariants (PRs violating these are not merged)

1. **Zero solo binary blobs** — system DLLs via `ctypes` or Tier-1 audited libs only.
2. **PerMonitorV2 DPI geometry** — all coordinates through `extra/core/geometry.py`.
3. **Dual-plane perception** — accessibility bounds first, vision as fallback.
4. **Closed-loop stall prevention** — mutating actions must verify screen/window delta.
5. **Universal engine** — no app-specific branches in `core/`/`mcp/`/`fastpath/`;
   app knowledge goes in declarative [[Skills]].

## Dev setup (Windows)

Prerequisites: Windows 10/11 64-bit, Python 3.10–3.13 (64-bit), PowerShell 5.1+, Git.

```powershell
git clone https://github.com/AIYantra/extra.git
cd extra
# create venv, install requirements.txt, then:
extra doctor
extra test
```

Linux/macOS: same flow with `./install.sh`; see [[Platform-Guides]].

## Tests

The repo carries an extensive verification suite (`tests/` — README cites 1,883
tests). Run `extra test` before opening a PR, and add tests with behavior changes.

## Editing this wiki

The wiki is a git repo — no web-only editing required:

```bash
git clone https://github.com/AIYantra/extra.wiki.git
cd extra.wiki
# edit Home.md, _Sidebar.md, or any page, then:
git add <files> && git commit -m "docs: ..." && git push origin master
```

Rules: every technical claim anchored to a file/symbol; keep `_Sidebar.md` in
sync (no red links); mermaid for diagrams; never commit secrets, private URLs,
or internal dates.

Related: [[Architecture]] (what to preserve), [[Roadmap]] (where help is needed).
