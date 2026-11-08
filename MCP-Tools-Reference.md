# MCP Tools Reference

Complete inventory of the **41 native tools** (v0.3.5) Extra exposes to AI
assistants over MCP (stdio/SSE). Source: `src/extra/mcp/server.py` (`@server.tool()`).

> Note: the README's tool table ("20 tools") is outdated — this page is generated
> from server code and is the accurate list.

Conventions: coordinates are physical pixels unless `normalized: true` (`[0, 1000]`
space); `monitor_index` selects the display; `auto_distill` shrinks observation
payloads to save tokens.

## Perception & semantics

| Tool | Purpose & key params |
| :--- | :--- |
| `extra_screenshot` | Capture frame: `monitor_index`, `crop_box`, `annotate_ui` (SoM badges), `save_to_file`, `file_path`, `include_base64`, `auto_distill` |
| `extra_translate_screen` | Screen → markdown + coords: `window_title`/`hwnd`, `format`, `include_coordinates`, `interactive_only`, `max_elements`, `force_vision` |
| `extra_inspect_ui` | Scan accessibility tree: `window_title`/`hwnd`, `interactive_only`, `max_elements`, `mode` |
| `extra_click_element` | Click by accessible ID/query: `element_id`, `query`, `force` |

## Mouse, typing & windows

| Tool | Purpose & key params |
| :--- | :--- |
| `extra_click` | Click at `x`,`y` or `target=`; `button`, `clicks`, `normalized`, `canvas_relative`, `monitor_index`, `human_like`, `speed`, `profile`, `auto_distill` |
| `extra_mouse_move` | Cursor flight: `x`, `y`, `human_like`, `speed`, `style` (bezier), `normalized`, `monitor_index` |
| `extra_drag` | Drag `start_x/y` → `end_x/y`; `button`, `duration`, `human_like`, `normalized`, `canvas_relative`, `monitor_index` |
| `extra_stroke` | Brush splines: `points` or `points_file`, `button`, `duration`, `smooth`, `normalized`, `canvas_relative`, `monitor_index` |
| `extra_type` | Inject `text`; `press_enter`, `use_clipboard`, `html` (rich paste), `force`, `auto_distill` |
| `extra_hotkey` | Send shortcut: `keys` (e.g. `Ctrl+C`), `force` |
| `extra_scroll` | Wheel: `delta`/`clicks`, `direction`, `horizontal` |
| `extra_focus_window` | Activate window: `window_title`/`hwnd`, `timeout` |
| `extra_snap_layout` | Dock windows: `layout` (side_by_side…), `left_window`, `right_window`, `center_window`, `window`/`windows`, `monitor_index` |
| `extra_confirm_modal` | Drive dialogs: `action` (send/…), `button_query`, `window_title`, `timeout_sec` |
| `extra_batch_actions` | Atomic action list: `actions` or `actions_file`, `auto_settle`, `strict_ink`, `auto_distill`, `mode` |
| `extra_subtask_run` | Guarded subtask: `intent`/`actions`, `expected_elements`, `unwanted_elements`, `timeout_sec`, `mode` |

## Apps, browser & files (FastPath)

| Tool | Purpose & key params |
| :--- | :--- |
| `extra_launch` | Open app/URL: `app_name`, `args`, `profile`, `maximize` |
| `extra_browser` | DOM ops: `action`, `url`, `selector`, `value`, `target` (sandbox/live), `channel`, `url_match` |
| `extra_form_fill` | Fill + submit: `fields`, `submit`, `submit_selector`, `target`, `url_match`, `port` (9222), `channel`, `title_match` |
| `extra_fs_batch` | Batch files: `operation`, `base_dir`, `rules`, `files`, `renames`, `deletes` |
| `extra_execute_bridge` | Run code: `runtime`, `payload`, `args`, `expected_artifacts`, `timeout_sec`, `env` |
| `extra_harness_run` | App CLI: `harness`, `command`, `json_output`, `auto_visualize`, `working_dir`, `timeout_sec` |
| `extra_hub_manage` | Harness hub: `action`, `harness_name`, `query`, `category`, `force_refresh` |
| `extra_harness_synthesize` | Build harness: `software_path_or_repo`, `phase_target`, `custom_guidance`, `output_dir` |
| `extra_workspace_export` | Export web artifacts: `url_or_id`, `output_path`, `export_format` (pdf), `app_type`, `workspace_dir`, `archive_name` |
| `extra_verify_lineage` | Provenance check: `file_path`/`workspace_path`, `expected_origin` |
| `extra_verify_state` | End-state assert: `window_title`, `expected_tabs`/`expected_slides`/`expected_sections`, `min_words`/`min_cells`, `doc_type`, `claims` |

## Session, safety & modes

| Tool | Purpose & key params |
| :--- | :--- |
| `extra_set_mode` | Speed/verification mode: `mode` (`turbo`, `balanced`, `smart`) |
| `extra_soul_wait` | Settle gate: `condition` (`settled`), `timeout_sec`, `check_interval_ms` |
| `extra_task_start` | Begin session: `task_name`, `task_objective`, `monitor_index`, `mode` (halo on) |
| `extra_task_complete` | End session: `summary`, `success`, `claims`, `auto_screenshot`, `play_chime` |
| `extra_indicate_status` | Manual indicator: `status`, `message`, `play_sound` |
| `extra_stats` | Impact metrics: time, tokens, cost saved (no params) |
| `extra_child_session_status` | Child session health (no params) |
| `extra_pip_control` | PiP preview window: `action` (`status`, …) |

## Memory, skills & planning

| Tool | Purpose & key params |
| :--- | :--- |
| `extra_recall_memory` | Episodic recall (KùzuDB): `query`, `app_name`, `top_k` |
| `extra_scout_app` | App discovery: `app_name`, `force_refresh`, `custom_notes` → SKILL playbook |
| `extra_evolve_skill` | Crystallize fast path: `app_name`, `workflow_summary`, `instructions`, `friction_points`, `solutions_found`, `skill_name`, `fastpath_file`, `is_golden_path` |
| `extra_curate_skills` | Audit/sanitize skill library: `sanitize` |
| `extra_blueprint_start` | Plan with milestones: `title`, `task_type`, `milestones`, `metadata` |
| `extra_blueprint_milestone` | Advance plan: `task_id`, `milestone_id`, `action`, `result`/`error`/`summary`, `auto_rollback` |

## CLI equivalents

Many tools have CLI twins for humans and scripts (`extra click`, `extra type`,
`extra hotkey`, `extra snap`, `extra inspect`, `extra launch`, `extra doctor`,
`extra onboard`, `extra mode`, `extra stats`, `extra curate`, …). Run
`extra --help` for the full list.

Related: [[Architecture]], [[Skills]], [[Memory-and-Evolution]].
