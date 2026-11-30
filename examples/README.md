# HiFRAM Example Models

This folder provides curated example models demonstrating **HiFRAM**'s hierarchical modeling, FRAM/xFMV interoperability, and multi-agent simulation capabilities.

> **Open any model directly in the HiFRAM Web App:** [https://hifram-app.web.app/](https://hifram-app.web.app/)

---

## Included Models

### 1. Ship Mooring Operations — Multi-Agent Hierarchical Model
- **File:** [`01_ShipMooring_rev_20.hifram`](01_ShipMooring_rev_20.hifram)
- **Format:** Native HiFRAM JSON (`.hifram`)
- **Scale:** 28 functions · 51 couplings
- **Key Features Showcased:**
  - **Multi-level container hierarchy** with 5 subsystem containers (`Ships`, `Harbour Master`, `CONSTRAINTS`, `EVENTS`, `Pilots`) alongside top-level domain functions (`Weather Conditions`, `Docks`, `Tugboats`).
  - **Dynamic Agent Populations** across 4 entities (`Ships`, `Pilots`, `Docks`, `Tugboats`), including concurrent **Container Populations** (`Ships`, `Pilots`) with isolated per-instance internal connection states (`_connState`) and FIFO input queues.
  - **3-Tier OOP Scripting** with a Global Model Base (`__model__`) `HexFunction` script sharing attributes and helper methods across subsystems and agents.
  - **Custom `ModelStyle` &amp; Grouped Variable Watches** configured for live multi-instance telemetry monitoring during simulation.

### 2. Formula 1 Pit Stop (Work-as-Done) — Hierarchical FRAM Model
- **File:** [`F1Pit_Stop_WAD_231_HiFRAM_Hierarchy.xfmv`](F1Pit_Stop_WAD_231_HiFRAM_Hierarchy.xfmv)
- **Format:** Extended FRAM Model Visualiser XML (`.xfmv`)
- **Scale:** 37 functions (33 operational leaf functions + 4 hierarchical subsystem containers) · 65 couplings
- **Key Features Showcased:**
  - **Classic FRAM `.xfmv` interoperability** enhanced with HiFRAM hierarchical grouping (`<Groups>`), organizing the 4-wheel pit stop operations into clean subsystem containers: `Remove Lugs`, `Remove Tyres`, `Put Tyres`, and `Put Lugs`.
  - **Automatic cross-boundary coupling routing** between parent container ports and internal child functions, eliminating flat FRAM diagram clutter while remaining compatible with `.xfmv` workflows.
  - Ideal for testing HiFRAM's **Root / Main / Application** hierarchy views, **Sub-Model Drill-In** (`Ctrl + Double-Click`), and the **4-Pass `Tidy`** auto-arrange engine.

---

## How to Open &amp; Simulate an Example

1. Download the `.hifram` or `.xfmv` file from this folder (click the file on GitHub, then click **Download raw file**).
2. Navigate to **[https://hifram-app.web.app/](https://hifram-app.web.app/)** and sign in.
3. Click **File → Import File (`.hifram`, `.xfmv`)...** in the top toolbar and select the downloaded file.
4. **Explore the hierarchy:**
   - Use the left **Hierarchy Treeview** or `Ctrl + Double-Click` any container hexagon to drill into its nested sub-model.
   - Click the canvas background (deselect all) to inspect the **Model Inspector** (`Overview`, `Behavior & Data`, `Style`).
5. **Run the simulation:**
   - Click **↻ Reset &amp; Initialise**, then **▶ Play** or **⏭ Step** in the simulation bar.
   - Open the **Variables** panel to inspect live grouped values across all population instances, or press `D` on any function to inspect its ES6 `HexFunction` script in the Debugger.
