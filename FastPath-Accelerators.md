# FastPath Accelerators

Deterministic shortcuts that skip the mouse entirely: when Extra can do it via
API, shell, or DOM, it doesn't click. Code: `src/extra/fastpath/`.

## The problem

Pixel-driving everything is slow and brittle. Launching an app via Start-menu
clicks takes seconds and breaks on every UI redesign; a direct launch takes
milliseconds and never breaks.

## The approach

Route around the GUI wherever a programmatic path exists:

| FastPath | Module | What it does |
| :--- | :--- | :--- |
| Shell launcher | `shell.py` | Native app/URL launch with crash-recovery suppression |
| Browser bridge | `browser.py`, `cdp_attach.py` | Playwright + Chrome DevTools Protocol: DOM extract, live-tab attach |
| Filesystem engine | `fs.py` | Batch file ops, Defender Controlled-Folder-Access compliant |
| Code bridge | `bridge.py` | Execute runtime payloads with expected artifacts + timeout |
| CLI harnesses | `cli_harness.py`, `cli_hub.py` | App-native CLIs as tools; hub discovery + synthesis |
| Form fill | (browser) | Field-map form completion + submit on live or sandbox tabs |
| Web workspace | `web_workspace.py` | Export/verify web artifacts (PDF), lineage + state checks |

## What your AI calls

| Tool | Purpose |
| :--- | :--- |
| `extra_launch` | Open app/utility/URL (`calc`, `notepad`, `edge`, …), optional args/profile |
| `extra_browser` | DOM actions on `sandbox` or live tabs (`action`, `url`, `selector`, `channel`) |
| `extra_form_fill` | Fill + submit forms from a field map, live or sandbox |
| `extra_fs_batch` | Batch filesystem ops (`operation`, `rules`, `files`, `renames`, `deletes`) |
| `extra_execute_bridge` | Run code payloads in a runtime with artifact verification |
| `extra_harness_run` | Run an app CLI harness command with JSON output + auto-visualize |
| `extra_hub_manage` | Discover/list/manage CLI harnesses |
| `extra_harness_synthesize` | Generate a harness for new software from path or repo |
| `extra_workspace_export` | Export web workspaces (PDF/…) with archive control |
| `extra_verify_lineage` | Confirm an artifact came from an official web export |
| `extra_pip_control` / `extra_child_session_status` | PiP preview window + child session health |

## Trade-offs

- FastPaths are **per-app/per-site work** (see [[Skills]]): the generic mouse path
  works everywhere but slower; FastPaths are fast but must be built and maintained.
- Live-tab CDP attach requires a debuggable browser port (default `9222`); sandbox
  mode avoids touching the user's live browser.

Related: [[Skills]], [[Input-and-Execution]], [[MCP-Tools-Reference]].
