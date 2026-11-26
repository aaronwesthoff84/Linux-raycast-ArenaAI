# Linux-raycast-ArenaAI: Next-Generation Architectural Specification & Implementation Plan

**Author:** Review & Planning Subagent  
**Date:** September 12, 2026  
**Target Repository:** `aaronwesthoff84/Linux-raycast-ArenaAI`  
**Current Baseline:** Release `v1.0.0` (Commit `ed18e00`)  
**Associated GitHub Issues:** #11, #12, #13, #14, #15, #16  

---

## 1. Executive Architectural Review & Baseline Assessment

### 1.1 Existing Architecture
`Linux-raycast-ArenaAI` is built on a decoupled, two-tier architecture running inside a single process:
1. **Frontend (`raycast_linux.frontend`)**:
   - Built with **GTK4** and styled with CSS (`styles.css`).
   - `PaletteWindow` acts as the floating search/action launcher.
   - `ChatWindow`, `SettingsWindow`, and `SetupWindow` handle secondary workflows.
   - Asynchronous HTTP dispatch via `ApiClient` with worker thread pool dispatching callbacks back to the GTK main loop via `GLib.idle_add`.
2. **Backend (`raycast_linux.backend`)**:
   - In-process **FastAPI** daemon running on an isolated asyncio loop over `127.0.0.1:<random-port>`.
   - `ServiceHub` orchestrates `AppService`, `FileIndex`, `ClipboardService`, `SnippetService`, `WindowProviders`, `GlobalShortcutPortal`, and `ChatService`.
   - Headless-safe: Backend has zero dependencies on `gi.repository.Gtk` and can run standalone via `raycast-linux server`.
3. **Logic & Algorithms (`raycast_linux.logic`)**:
   - `calculator.py`: Shunting-yard safe expression parser (no `eval`) supporting algebraic operators, math functions, constants, and scientific notation.
   - `units.py`: Linear conversion engine for temperatures, distances, masses, and volumes.
   - `fuzzy.py`: Subsequence fuzzy scorer with boundary, consecutive, and exact-case bonuses.
4. **Test Suite (`tests/`)**:
   - 51 passing unit and logic tests covering calculator, fuzzy matching, desktop entry parsing, unit conversion, settings, snippets, and window provider mocks.

### 1.2 Identified Architectural Deficiencies & Bottlenecks
| Subsystem | Current Implementation | Deficiencies & Bottlenecks |
| :--- | :--- | :--- |
| **Window Layering** | Standard `Gtk.Window` (`xdg_toplevel`) | Under Wayland, cannot enforce screen coordinates, center on active screen, or guarantee exclusive instant keyboard focus. Prone to compositor tiling and focus-stealing issues. |
| **Extensions** | Hardcoded internal categories | No plugin or extension system. Community cannot contribute custom actions or integrations without forking the codebase. No IPC sandbox boundaries. |
| **Window Navigation** | Blind snap commands (`left`, `right`) | No window listing, no workspace queries, no window preview or search, and no mechanism to switch focus across workspaces. |
| **Clipboard History** | 1.0s polling via `wl-paste` | Inefficient CPU consumption; fails to capture rapid clipboard churn; zero detection or masking of passwords/tokens; no quick-paste into target apps. |
| **Local AI** | Standalone Hermes chat window | Confined to multi-turn chat at `:8642`. Lacks inline prompt actions (summarize, fix grammar, translate), Ollama discovery, and primary selection grab. |
| **CI / Automation** | Basic `.github/workflows/ci.yml` | Lacks dispatch automation for Jules agents, headless display harness, and strict Matt Pocock architectural typing gates. |

---

## 2. Next-Generation Core Enhancements

```
+--------------------------------------------------------------------------------------------------+
|                                    RAYCAST-LINUX ARCHITECTURE                                    |
+--------------------------------------------------------------------------------------------------+
|                                                                                                  |
|   +------------------------------------------------------------------------------------------+   |
|   |                                  GTK4 FRONTEND LAYER                                     |   |
|   |                                                                                          |   |
|   |   +--------------------------+    +--------------------------+    +------------------+   |   |
|   |   | PaletteWindow            |    | LayerShellManager        |    | Quick-Paste Hub  |   |   |
|   |   | - Top-anchored overlay   |    | - wlr-layer-shell-v1     |    | - wtype / ydotool|   |   |
|   |   | - Live streaming prompts |    | - Exclusive keyboard grab|    | - Refocus target |   |   |
|   |   | - Dynamic extension view |    | - Multi-monitor center   |    | - Keystroke synth|   |   |
|   |   +--------------------------+    +--------------------------+    +------------------+   |   |
|   +---------------------------------------------+--------------------------------------------+   |
|                                                 | API Client (Worker Pool -> GLib.idle_add)      |
|   +---------------------------------------------v--------------------------------------------+   |
|   |                              FASTAPI BACKEND SERVICE HUB                                 |   |
|   |                                                                                          |   |
|   |   +--------------------+  +--------------------+  +------------------+  +------------+   |   |
|   |   | WindowHubService   |  | ExtensionService   |  | ClipboardWatcher |  | AI Service |   |   |
|   |   | - Hyprland IPC     |  | - Manifest loader  |  | - Event-driven   |  | - Ollama   |   |   |
|   |   | - Sway tree parse  |  | - Subprocess pool  |  | - Sensitive mask |  | - llama.cpp|   |   |
|   |   | - GNOME DBus       |  | - JSON-RPC 2.0 stdio|  | - Rich snippets |  | - Actions  |   |   |
|   |   +--------------------+  +--------------------+  +------------------+  +------------+   |   |
|   +------------------------------------------------------------------------------------------+   |
+--------------------------------------------------------------------------------------------------+
```

---

## 3. Detailed Component Specifications

### 3.1 Wayland Native Global Layer-Shell & Overlay Daemon (Issue #11)
- **Protocol**: `wlr-layer-shell-unstable-v1` via `gtk4-layer-shell`.
- **Target Compositors**: Hyprland, Sway, River, labwc, Wayfire.
- **Layer & Margins**:
  - Layer: `gtk4_layer_shell.Layer.OVERLAY` (above all normal windows and fullscreen applications).
  - Anchors: Top edge anchor (`Edge.TOP = True`), centered horizontally.
  - Margin: Configurable top margin (default: 15% screen height or 120px).
- **Keyboard Interactivity**:
  - In visible state: `KeyboardMode.EXCLUSIVE` ensuring immediate capture of all keystrokes.
  - In hidden state: `KeyboardMode.NONE`.
- **Active Monitor Tracking**:
  - Query GDK display monitor list and current cursor coordinates to position the layer surface on the active monitor dynamically.
- **Fallback Seam**:
  - Graceful degradation to standard `Gtk.Window` on X11 and compositors without `zwlr_layer_shell_v1` (e.g., unmodified GNOME Shell).

### 3.2 Dynamic Extension SDK & Isolated Subprocess Runner (Issue #12)
- **Design Philosophy**: Strict process isolation. Community code executes in a separate process with bounded capabilities.
- **Extension Discovery**:
  - User path: `~/.local/share/raycast-linux/extensions/<ext-id>/`
  - System path: `/usr/share/raycast-linux/extensions/<ext-id>/`
- **Declarative Manifest (`manifest.json`)**:
```json
{
  "$schema": "https://raycast-linux.org/schemas/extension-v1.json",
  "name": "system-monitor",
  "title": "System Resource Monitor",
  "description": "Inspect CPU, memory, and top processes",
  "version": "1.0.0",
  "author": "community",
  "entrypoint": "main.py",
  "runtime": "python3",
  "permissions": ["system:process"],
  "commands": [
    {
      "id": "top-processes",
      "title": "Top Processes",
      "mode": "view",
      "keywords": ["cpu", "ram", "top", "kill"]
    }
  ]
}
```
- **IPC Protocol (JSON-RPC 2.0 over Stdio)**:
  - Backend sends:
    - `{"jsonrpc": "2.0", "method": "extension.init", "params": {"config": {...}}, "id": 1}`
    - `{"jsonrpc": "2.0", "method": "command.execute", "params": {"command": "top-processes", "query": ""}, "id": 2}`
  - Subprocess responds with host commands:
    - `{"jsonrpc": "2.0", "method": "raycast.renderList", "params": {"items": [{"id": "1", "title": "firefox", "subtitle": "8% CPU"}]}}`
- **Fault-Tolerance**:
  - 5-second search query timeout; 30-second action timeout.
  - Auto-kill hung processes (`SIGTERM` -> 500ms -> `SIGKILL`).
  - Process failure emits a user-friendly UI toast without crashing the daemon.

### 3.3 Window & Workspace Navigation Hub (Issue #13)
- **Data Models**:
```python
class WindowItem(BaseModel):
    id: str               # e.g., Hyprland window address "0x55d1a8e" or Sway con_id 14
    title: str            # Window title
    app_id: str           # Application identifier / class
    workspace_id: str     # Workspace ID
    workspace_name: str   # Workspace display name
    is_focused: bool      # True if currently focused
    pid: int | None       # Process ID

class WorkspaceItem(BaseModel):
    id: str
    name: str
    monitor: str
    is_active: bool
    windows_count: int
```
- **Compositor Integrations**:
  1. **Hyprland**:
     - Query: `hyprctl clients -j` and `hyprctl workspaces -j`.
     - Focus: `hyprctl dispatch focuswindow address:{id}`.
     - Close: `hyprctl dispatch closewindow address:{id}`.
     - Move: `hyprctl dispatch movetoworkspace {ws_id},address:{id}`.
  2. **Sway**:
     - Query: `swaymsg -t get_tree` (traverse tree for containers with non-empty `app_id` or `window_properties`).
     - Focus: `swaymsg [con_id={id}] focus`.
     - Close: `swaymsg [con_id={id}] kill`.
  3. **GNOME Wayland**:
     - Query and focus via DBus `org.gnome.Shell.Introspect` and Mutter window management.
  4. **X11**:
     - Query: `wmctrl -l -p -x`.
     - Focus: `xdotool windowactivate {id}`.
     - Close: `xdotool windowclose {id}`.

### 3.4 Clipboard History & Rich Snippet Manager (Issue #14)
- **Event-Driven Ingestion**:
  - Replace 1Hz polling with `wl-paste --watch` (invoking a hook on clipboard change).
  - Fallback to polling only if `wl-paste --watch` is unavailable.
- **Sensitive Token Masking**:
  - Inspection of MIME types: `application/x-vnd.keepassxc.password`, `x-kde-passwordManagerHint=secret`.
  - Regex pattern matchers for:
    - AWS Keys (`AKIA[0-9A-Z]{16}`)
    - GitHub PATs (`ghp_[0-9a-zA-Z]{36}`, `github_pat_...`)
    - OpenAI / Anthropic Keys (`sk-[a-zA-Z0-9]{20,}`)
    - SSH Private Keys (`-----BEGIN OPENSSH PRIVATE KEY-----`)
    - High-entropy bearer tokens and JWTs
  - Masked UI display: `•••••••••••• (Sensitive Token)`.
  - Security guarantee: Excluded from persistent disk storage or encrypted with machine-local key.
- **Quick-Paste Automation**:
  - Workflow: Selecting an item immediately hides the palette, executes `hub.windows.refocus()`, and injects synthetic paste:
    - Wayland: `wtype -M ctrl -k v -m ctrl` (or `ydotool`).
    - X11: `xdotool key --clearmodifiers ctrl+v`.
- **Rich Snippet Templates**:
  - Variables: `{clipboard}`, `{date}`, `{date:FORMAT}`, `{time}`, `{uuid}`, `{cursor}`.
  - Template engine resolves placeholders dynamically at insertion time.

### 3.5 Local AI Assistant & Prompt Action Runner (Issue #15)
- **Inference Endpoints**:
  - **Ollama**: `http://127.0.0.1:11434` (endpoints: `/api/tags`, `/api/generate`, `/api/chat`).
  - **llama.cpp / LocalAI**: `http://127.0.0.1:8080/v1` (OpenAI-compatible `/v1/chat/completions`).
  - **Hermes**: `http://127.0.0.1:8642` (existing).
- **Auto-Discovery**:
  - Probes ports 11434, 8080, and 8642 at startup and caches available models.
- **Prompt Action Library**:
  - `summarize`: "Summarize the following text concisely in markdown bullet points: {selection}"
  - `grammar`: "Fix spelling, grammar, and style without altering tone: {selection}"
  - `explain_code`: "Explain this code snippet and point out potential bugs or performance bottlenecks: {selection}"
  - `translate`: "Translate this text accurately into {language}: {selection}"
  - `custom`: User-created prompt templates stored in `prompts.json`.
- **Primary Selection Integration**:
  - Automatically captures active Wayland primary selection (`wl-paste --primary`) when launcher opens with an AI command.
- **Inline Streaming UI**:
  - Text streams token-by-token directly into an embedded preview pane in `PaletteWindow`.
  - Shortcuts: `Enter` = Copy; `Ctrl+Enter` = Replace selection via Quick-Paste; `Ctrl+O` = Open in `ChatWindow`.

---

## 4. Engineering Standards & Quality Seams (Matt Pocock Standards)

1. **Strict Types & Schemas**:
   - Every API request and response must have a Pydantic `BaseModel` schema with typed attributes.
   - Python code must use `from __future__ import annotations` and explicit type annotations on all function signatures.
   - No implicit `Any` or untyped dict returns across public service seams.
2. **Predictable Failure Modes & Graceful Degradation**:
   - If a compositor tool (`hyprctl`, `swaymsg`, `wtype`, `wl-clipboard`) is missing, the system returns `{ "ok": False, "code": "TOOL_MISSING", "message": "..." }` rather than throwing uncaught exceptions or crashing.
   - Headless safety: The backend must run completely free of GTK imports for CLI and testing environments.
3. **Test-Driven Development (Red-Green-Refactor)**:
   - All new features must be preceded by unit test specifications.
   - Isolation: Tests must use isolated temporary directories (`tmp_path` with basetemp overrides) and mock all external binaries.

---

## 5. Jules CI/CD Automation Matrix (Issue #16)

### 5.1 Workflow Architecture (`.github/workflows/jules-dispatch.yml`)
- **Triggers**:
  - `workflow_dispatch`: Manual execution with parameters (`issue_id`, `pr_id`, `dry_run`).
  - `issues`: Labeled with `agent:jules`.
  - `pull_request`: Opened or updated by automated agents.
- **Matrix**: Ubuntu Latest with Python 3.11.
- **System Dependencies**:
  - `libgirepository1.0-dev`, `libcairo2-dev`, `gir1.2-gtk-4.0`, `python3-gi`, `wl-clipboard`, `xvfb`, `weston`.

### 5.2 Quality Gates
1. **Linter & Formatting**:
   - `ruff check .`
   - `ruff format --check .`
2. **Static Type Checking**:
   - `mypy raycast_linux --ignore-missing-imports --disallow-untyped-defs`
3. **Test Execution**:
   - `xvfb-run pytest tests/ -v --cov=raycast_linux --cov-report=xml`
4. **Diagnostic Smoke Tests**:
   - `python -m raycast_linux doctor`
   - `python -m raycast_linux env`
   - `python -m raycast_linux --version`
5. **Package Integrity**:
   - `bash packaging/build-source.sh`
   - `cd packaging && sha256sum -c SHA256SUMS`

---

## 6. GitHub Issue Roadmap & Traceability

| Issue ID | Title | Area | Risk | State |
| :--- | :--- | :--- | :--- | :--- |
| **#11** | Wayland Native Global Layer-Shell & Overlay Daemon for Zero-Latency Palette Activation | `area:wayland` | Medium | `state:ready` |
| **#12** | Dynamic Extension SDK & Isolated Subprocess Runner with Declarative Manifests | `area:extensions` | High | `state:ready` |
| **#13** | Window & Workspace Navigation Hub with Hyprland, Sway, and GNOME Compositor IPC | `area:windows` | Medium | `state:ready` |
| **#14** | Clipboard History Engine with Sensitive Token Masking and Rich Snippet Automation | `area:clipboard` | Medium | `state:ready` |
| **#15** | Local AI Assistant and Prompt Action Runner with Ollama & Local Inference Endpoints | `area:ai` | Medium | `state:ready` |
| **#16** | Implement Jules CI/CD Dispatch Automation Workflow and Quality Verification Gates | `area:ci-cd` | Low | `state:ready` |

---

## 7. Verification & Validation Plan

### 7.1 Automated Testing Commands
```bash
# Run complete test suite with custom basetemp (Windows & Linux compatible)
pytest tests/ -v --basetemp=.pytest_temp

# Run unit tests for specific modules
pytest tests/test_calculator.py tests/test_fuzzy.py -v
pytest tests/test_windows.py tests/test_snippets.py -v

# Run headless API test suite (Linux / CI)
pytest tests/test_api.py tests/test_chat.py -v

# Run code style and type safety checks
ruff check .
mypy raycast_linux
```

### 7.2 Headless Smoke Verification
```bash
# Verify environment detection
python -m raycast_linux env

# Verify system diagnostics and doctor checks
python -m raycast_linux doctor

# Test standalone API server launch
python -m raycast_linux server &
CURL_PORT=$(python -c "import json, os; print(json.load(open(os.path.expanduser('~/.local/state/raycast-linux/api.json')))['port'])")
curl -s http://127.0.0.1:$CURL_PORT/api/health
kill %1
```
