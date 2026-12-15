<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hifram-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hifram-logo.svg" />
    <img src="assets/hifram-logo.svg" alt="HiFRAM — Hierarchical Functional Resonance Modeler" width="320" />
  </picture>
</p>

<h1 align="center">HiFRAM — Hierarchical Functional Resonance Modeler</h1>

<p align="center">
  <strong>Version 0.9.3</strong> · Multi-level Hierarchical &amp; Multi-Agent FRAM Modeling, Validation, and Simulation Platform
</p>

<p align="center">
  <a href="https://hifram-app.web.app/">
    <img src="https://img.shields.io/badge/Launch%20App-hifram--app.web.app-f5a623?style=for-the-badge&logo=firebase&logoColor=white" alt="Launch HiFRAM Web App" />
  </a>
  <a href="https://mdenino72.github.io/HiFRAM/">
    <img src="https://img.shields.io/badge/User%20Manual-Online%20Docs-0284c7?style=for-the-badge" alt="Online User Manual" />
  </a>
  <a href="docs/HiFRAM_User_Manual_v0.9.3.pdf">
    <img src="https://img.shields.io/badge/User%20Manual-PDF%20(v0.9.3)-dc2626?style=for-the-badge" alt="User Manual PDF" />
  </a>
  <a href="release-notes/v0.9.3.md">
    <img src="https://img.shields.io/badge/Release-v0.9.3-16a34a?style=for-the-badge" alt="Release v0.9.3" />
  </a>
</p>

---

## 🌐 Live Web Application

Access **HiFRAM** directly in your browser (no local installation required):

> **👉 [https://hifram-app.web.app/](https://hifram-app.web.app/)**

> **Note:** This public repository hosts the **English documentation** (online navigable manual and PDF), **example models**, and **official release notes** for HiFRAM.

---

## Overview

**HiFRAM** (*Hierarchical Functional Resonance Modeler*) is a web-based modeling, validation, layout, and discrete-cycle simulation platform built on the **Functional Resonance Analysis Method (FRAM)** and compatible with the **FMI (FRAM Model Interpreter) Basic+ V3** specification.

Built around an interactive SVG canvas, HiFRAM preserves full bidirectional compatibility with classic FRAM `.xfmv` models (FRAM Model Visualiser) while introducing multi-level functional hierarchies, 3-tier object-oriented ES6 scripting (`Model → Container → Leaf`), dynamic leaf and container agent populations with per-instance state isolation, FIFO queues and configurable signal persistence (`Persistent (∞)` / `Consume`), hierarchical CSV lookup tables, live external API/WebSocket data connectors, a dockable/pop-out multi-monitor script debugger, **in-app Interactive Guided Tutorials**, and a multimodal AI modeling assistant.

Models can be imported and exported in native `.hifram` (JSON) and `.xfmv` (XML) formats via the unified **Export Model Modal** (custom file name, full or partial scope, folder picker / *Save As…*), as well as CSV tables, vector/raster diagrams (`SVG`, `PNG`, `JPEG`), and structured technical specification reports (`HTML`, `Markdown`).

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`README.md`](README.md) | Overview of HiFRAM v0.9.3, key capabilities, guided &amp; video tutorials, and quick-start links. |
| [`docs/`](docs/) | Complete English User Manual in both **PDF** ([`HiFRAM_User_Manual_v0.9.3.pdf`](docs/HiFRAM_User_Manual_v0.9.3.pdf)) and **navigable HTML** ([`docs/index.html`](docs/index.html), live on [GitHub Pages](https://mdenino72.github.io/HiFRAM/)), plus direct link to the hosted app manual. |
| [`examples/`](examples/) | Ready-to-open HiFRAM &amp; FRAM example models ([`01_ShipMooring_rev_20.hifram`](examples/01_ShipMooring_rev_20.hifram), [`F1Pit_Stop_WAD_231_HiFRAM_Hierarchy.xfmv`](examples/F1Pit_Stop_WAD_231_HiFRAM_Hierarchy.xfmv)). |
| [`release-notes/`](release-notes/) | Detailed release notes for official releases ([`v0.9.3`](release-notes/v0.9.3.md), [`v0.9.2`](release-notes/v0.9.2.md), [`v0.9.1`](release-notes/v0.9.1.md), [`v0.9.0`](release-notes/v0.9.0.md)). |

---

## Key Features & Architecture (v0.9.3)

### 1. Multi-Level Hierarchy, Isolated Agent Populations, Signal Persistence & 3-Tier OOP Inheritance
- **Global Model Tier (`__model__`)**: Extend `HexFunction` at the model level (`class Model extends HexFunction`) to declare singleton shared attributes (accessible live across all functions without prefixes and preserved across population spawns) and shared helper methods inherited down the prototype chain.
- **Container Functions (Subsystems) & Container Populations**: Group nested sub-models cleanly (double-click to create child functions inside a container; `Ctrl + Double-Click` to drill into a dedicated sub-model view). Couplings route automatically across container boundaries (`Parent [X] → Child [X]` for `I, P, R, C, T`, and `Child [O] → Parent [O]`). Container populations maintain 1-to-1 bound child instances with isolated internal connection/port/queue state (`_connState`), interactive canvas (`◀` / `▶` / `Last`) and Inspector instance selectors, clean spawn/destroy trigger handling, and declarative initialization via `this.SpawnPayload` / `this.SpawnPayloads`.
- **Configurable Signal Persistence (`Persistent (∞)` vs. `Consume`), FIFO Queues & FRAM `Activate` Semantics**: Configure on any incoming coupling (`I, P, R, C, T`) whether signals are **Consumable** (default FRAM behavior — consumed upon firing) or **Persistent (`∞`)** (retained permanently across subsequent cycles until cleared) directly from the Coupling Inspector's *Signal Persistence* card or one-click Port Inspector pills, with automatic inheritance across container boundaries. Incoming couplings also maintain per-port FIFO queues (`componentQueues`) keyed by source instance identity (`inputs.getSourceInstance()`, `inputs.getSourceInstances()`, `return { broadcast: true }`), while `this.Activate` supports selective signal labels, activate-all (`1` / `true`), and explicit output suppression (`0` / `false` / `[]`).
- **Four-Stage Hexagon Lifecycle (`onCreate → onStart → onUpdate → onDestroy`)**: Deterministic lifecycle hooks for leaf functions, containers, populations, and the global model, seamlessly bridging classic FMI Basic+ V3 equations and modern ES6 JavaScript classes.

### 2. Interactive Guided Tutorials (In-App Step-by-Step Learning)
- **Built-in Guided Tutorials Engine (`🎓 Tutorials`)**: Launch directly from the top header (with a live `0/4`–`4/4` completion badge) or from the empty canvas (`🎓 Start a Guided Tutorial`).
- **4 Curated 6-Step Tracks**:
  1. **⚓ FRAM Essentials: Harbour Vessel Mooring** (*Beginner · ~5 min*) — Functions, aspects, named couplings, extra lateral sub-ports, 4-pass `Tidy`, and validation.
  2. **🚦 Hierarchy &amp; Sub-Models: Urban Traffic Intersection** (*Intermediate · ~6 min*) — Container subsystems, child decomposition, cross-boundary relays, and sub-model drill-down.
  3. **📦 Scripts, Debugger &amp; Simulation: Smart Logistics** (*Intermediate · ~8 min*) — Global Model `HexFunction` inheritance, ES6 leaf scripts, live variables, and step-by-step FMI simulation.
  4. **🚢 ABM Populations, CSV &amp; Reports: Port Terminal** (*Advanced · ~9 min*) — Dynamic ABM populations &amp; spawn triggers, CSV tariff `lookup()` scripts, multi-instance debugging, and technical report export.
- **Hands-On or Animated `⚡ Do it for me` Playback**: Follow non-blocking spotlight rings, live objective checks, and a draggable coachmark card (with checkpoint-restoring `← Back` and browser-saved progress), or click **`⚡ Do it for me`** to watch an animated demo cursor, click ripples, and curved drag arrows perform each step directly on the canvas.

### 3. Model-Wide Styling, Per-Node Multipliers & 4-Pass `Tidy` Layout Engine
- **3-Tab Model Inspector (`Overview` | `Behavior & Data` | `Style`)**: Features a 6-card metrics dashboard (`Functions`, `Couplings`, `Global Vars`, `Populations`, `CSV`, `Source Data`) and global `ModelStyle` controls for canvas background/grid colors, base hexagon dimensions (`px`), border/coupling strokes (`px`), and typography (`px`).
- **Granular Scaling & Batch Editing**: Apply per-node or batch (`Ctrl+A` / multi-select) scale multipliers (`×`), custom colors, **Function Images**, **Population** settings, **Source Data** connectors, and multi-coupling selection (`Ctrl+Click` / `Shift+Click` to select all couplings sharing a label). Extra sub-ports display aspect type badges, and the Hierarchy Treeview provides interactive tooltips.
- **4-Pass `Tidy` Auto-Arrange Engine**: Optimizes either the entire model (bottom-up across all hierarchy levels) or selected functions with a live progress bar, minimizing edge crossings and routing Bézier corridors around intermediate hexagons.

### 4. Hierarchical CSV Lookup Tables & Live External Data Sources (`Source Data`)
- **3-Tier CSV Lookup**: Attach spreadsheet CSV tables to individual leaf functions, containers (`Shared Data`), or the global model (`Global Data`), and query them via `lookup(row, col)` / `xref(row, col)` (automatic fallback `Leaf → Container → Model`) or explicitly via `modelLookup(row, col)`.
- **Live External Connectors (`api(sourceName, path)`)**: Connect `HTTP / REST (GET)` and `WebSocket (ws/wss)` feeds returning `JSON` or `CSV` at the leaf, container, or model level with `onActivation`, `live`, or `onExit` sampling modes, interactive Path Explorer (`🔌 Test / Fetch Now`), and local-only API key storage in browser `localStorage` (never exported into model files).

### 5. Pop-Out Multi-Monitor ES6 Script Debugger, Code Folding, Breakpoints & Live Telemetry
- **Floating, Dockable & External Pop-Out Debugger (`🐞` / `D` / `↗`)**: Detach the entire Script Debugger into a standalone external browser window for multi-monitor workflows (with automatic window geometry persistence and seamless **Dock back** preserving unsaved edits, breakpoints, and watches).
- **IDE-Grade Editor**: Syntax highlighting, dedicated script **Undo / Redo** (`↶` / `↷`), **Code Folding** (`▾` / `▸` in gutter, inline pills `⋯ } (N lines)`, **`⊟ Fold All`** `Alt+Shift+[`, **`⊞ Expand All`** `Alt+Shift+]`), automatic **occurrence highlighting** with match counter, context-aware IntelliSense (inherited attributes/methods, CSV keys/columns, `api()` JSON/CSV paths), clickable **line breakpoints** (including on `Model (Global)`), isolated test runs (`▶ Debug / Test Run`) with custom `Test Inputs ⚙`, and filterable execution logs.
- **Grouped Live Variables Panel**: Group watched variables by hexagon/node and inspect values across **all instances**, the **latest instance**, or any **specific population instance**, with drag-and-drop ordering and resizable columns.

### 6. Multimodal HiFRAM AI Assistant (Projects & Sessions)
- Organize conversations into multiple **Projects** and **Chat Sessions**, with portable `.hifram-project.json` and `.hifram-chat.json` import/export and rich Markdown response rendering (headings, lists, syntax blocks with one-click copy).
- **Multimodal Attachments (`📎`, Drag &amp; Drop, Paste)**: Upload **PDF (`.pdf`)**, **Word (`.docx`)**, text/model files (`.txt, .md, .csv, .json, .xml, .xfmv, .hifram`), and **images (`.png, .jpg, .webp, .gif, .bmp`)** directly into chats with **OpenAI**, **Anthropic Claude**, **Google Gemini**, or OpenAI-compatible endpoints to generate models, apply Undo/Redo-safe canvas action plans, and author `HexFunction` scripts.

---

## Video Tutorials Series

Watch the narrated English video series demonstrating how HiFRAM extends classic FRAM:

| Episode | Topic | Link |
| :--- | :--- | :--- |
| **Episode 0** | Classic FRAM (`.xfmv`) Compatibility &amp; Model Creation | [▶ Watch on YouTube](https://youtu.be/v3PbI6zFCwY) |
| **Part 1** | Multi-Level Hierarchy, Extra Sub-Ports (`L1, R1`) &amp; 4-Pass Tidy Layout | [▶ Watch on YouTube](https://youtu.be/Xl40fpzetzU) |
| **Part 2** | 3-Tier OOP Scripting, CSV Lookup Tables, Live APIs &amp; Script Debugger | [▶ Watch on YouTube](https://youtu.be/aikzlbiuXGM) |
| **Part 3** | Multi-Agent Populations, ModelStyle, Technical Reports &amp; AI Assistant | [▶ Watch on YouTube](https://youtu.be/TuEgep8gXp8) |

---

## Quick Start

1. Open the live web application at **[https://hifram-app.web.app/](https://hifram-app.web.app/)**.
2. Click **🎓 Tutorials** in the header (or **🎓 Start a Guided Tutorial** on an empty canvas) to learn HiFRAM interactively in minutes, **or** download one of the sample models from [`examples/`](examples/):
   - **[`01_ShipMooring_rev_20.hifram`](examples/01_ShipMooring_rev_20.hifram)** — Hierarchical multi-agent Port Ship Mooring simulation (28 functions, 5 container subsystems, 4 dynamic agent populations).
   - **[`F1Pit_Stop_WAD_231_HiFRAM_Hierarchy.xfmv`](examples/F1Pit_Stop_WAD_231_HiFRAM_Hierarchy.xfmv)** — Hierarchical Formula 1 Pit Stop (Work-as-Done) FRAM model in backward-compatible `.xfmv` format.
3. In HiFRAM, click **File → Import File (`.hifram`, `.xfmv`)...** and select the downloaded file.
4. Double-click or `Ctrl + Double-Click` container hexagons to explore nested subsystems, and press **Play** or **Step** in the simulation bar to run the model.

---

## Documentation

- **Live Online User Manual (App Hosting)**: [https://hifram-app.web.app/help.html](https://hifram-app.web.app/help.html)
- **Navigable Online User Manual (GitHub Pages)**: [https://mdenino72.github.io/HiFRAM/](https://mdenino72.github.io/HiFRAM/) ([`docs/index.html`](docs/index.html))
- **PDF User Manual (v0.9.3)**: [`docs/HiFRAM_User_Manual_v0.9.3.pdf`](docs/HiFRAM_User_Manual_v0.9.3.pdf)
- **In-App Help Center**: Press `?` or `F1` anywhere inside HiFRAM.

---

## Release Notes

| Version | Date | Highlights | Notes |
| :--- | :--- | :--- | :--- |
| **v0.9.3** | December 2026 | In-app **Interactive Guided Tutorials** (4 curated 6-step tracks across Port, Traffic, Logistics &amp; Port ABM with spotlight rings, live checks, and animated `⚡ Do it for me` demo playback), full FRAM `Activate` suppression/activate-all semantics (`0 / false` &amp; `1 / true`), Container Population spawn/destroy trigger isolation fixes, and updated Help &amp; User Manual. | [`release-notes/v0.9.3.md`](release-notes/v0.9.3.md) |
| **v0.9.2** | December 2026 | Configurable **Signal Persistence** (`Persistent (∞)` vs. `Consume`) on all incoming couplings with container inheritance, **Pop-Out external Script Debugger window (`↗`)** for multi-monitor workflows, debugger script Undo/Redo (`↶` / `↷`), unified **Export Model Modal** (`.hifram` / `.xfmv`), rich Markdown rendering in AI Chat, and **Report Issue** submission bug fix. | [`release-notes/v0.9.2.md`](release-notes/v0.9.2.md) |
| **v0.9.1** | November 2026 | Four-stage lifecycle (`onCreate`, `onStart`, `onUpdate`, `onDestroy`), isolated container population `_connState`, FIFO port queues, grouped/per-instance variable watches, `ModelStyle` &amp; multi-selection batch editing, 4-pass `Tidy` rewrite, Code Folding &amp; occurrence highlighting, multimodal AI Projects/Sessions. | [`release-notes/v0.9.1.md`](release-notes/v0.9.1.md) |
| **v0.9.0** | November 2026 | 3-tier OOP inheritance (`Model → Container → Leaf`), Global Model Base (`__model__`), live external `Source Data` connectors (`api()`), 3-tier CSV lookup, AI Modeling Assistant, Function Images, standalone English User Manual &amp; in-app Help Center, SVG/PNG/JPEG &amp; HTML/Markdown technical reports. | [`release-notes/v0.9.0.md`](release-notes/v0.9.0.md) |

See [`release-notes/README.md`](release-notes/README.md) for the full release index.
