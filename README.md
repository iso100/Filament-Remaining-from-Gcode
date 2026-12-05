# Bambu G-Code Remaining Filament Calculator

![Client-Side](https://img.shields.io/badge/100%25-Client--Side-00AE42?style=flat-square)
![Single-File](https://img.shields.io/badge/Architecture-Single--File%20HTML-161920?style=flat-square)
![No Build Step](https://img.shields.io/badge/Build%20Step-None-262b36?style=flat-square)
![Formats](https://img.shields.io/badge/Formats-.gcode%20%7C%20.gcode.3mf%20%7C%20.3mf-00AE42?style=flat-square)

A zero-install, single-file, 100% client-side web application for analyzing Bambu Studio `.gcode`, `.gcode.3mf`, and `.3mf` files locally in your browser. Given your printer's current layer, it calculates **exact remaining filament (grams & meters)**, **remaining print time**, **estimated local finish time**, and **spool weight margin** — with an optional wall-clock **Realtime Tracking** mode.

Designed for the classic mid-print question: *"My print is on layer 142 of 310 — do I have enough filament left on this spool to finish?"*

---

## Table of Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Typical Mid-Print Workflow](#typical-mid-print-workflow)
- [Built-In Empty Spool Presets](#built-in-empty-spool-presets)
- [Slicer & Printer Compatibility](#slicer--printer-compatibility)
- [How It Works](#how-it-works)
- [Known Limitations](#known-limitations)
- [Privacy & Offline Notes](#privacy--offline-notes)
- [Repository Structure](#repository-structure)

---

## Features

### File Ingestion & Multi-Plate Support
- **Direct `.gcode`, `.gcode.3mf`, and `.3mf` parsing** — automatically extracts `Metadata/plate_*.gcode` from zipped `.3mf` archives in the browser via JSZip.
- **Multi-plate selector** — switch between sliced plates inside a multi-plate `.3mf` project without re-uploading.
- **Drag-and-drop anywhere** — global window drag-and-drop overlay plus click-to-browse dropzone.
- **Built-in Sample Print** — click **Load Sample Print** to generate a 250-layer multi-material print and explore every control immediately.

### Filament Accounting & Sanity Check
- **Exact Remaining & Used Filament** in both grams (`g`) and meters (`m`), plus a live **Percent Remaining** progress bar.
- **Per-Slot / Material Breakdown** — displays filament color swatch, slot (`T0`, `T1`, ...), material type, total weight, and remaining length/weight for multi-material / AMS prints.
- **Live Diameter & Density Overrides** — edit any slot's filament diameter (`mm`) or density (`g/cm³`) inline to recalculate grams instantaneously.
- **Slicer Header Sanity Check** — compares parsed total weight against the slicer's header total and flags variance (`≤ 5%` green, `≤ 15%` amber, `> 15%` red).

### Print Time & Realtime Tracking
- **Time Readouts** — displays **Time Remaining**, **Elapsed Time**, **Estimated Local Finish Time** (with `TODAY` / `TOMORROW` / date badge, refreshed automatically), **Current Layer Time**, and **Average Layer Time**.
- **Realtime Tracking Mode** — anchors to `Date.now()` with 1-second updates and smooth sub-layer interpolation across all readout cards and the chart.
- **Bambu Speed Mode Compensation** — supports **Silent (`50%`)**, **Standard (`100%`)**, **Sport (`124%`)**, and **Ludicrous (`166%`)** speed multipliers.
- **Seamless Re-Sync & Background Catch-Up** — nudge or scrub the layer at any time to re-anchor live tracking, and automatically catch up via `visibilitychange` when returning from a background tab.

### Model Thumbnail & On-Demand 3D Toolpath Preview
- **Automatic Embedded Thumbnail** — extracts and displays the slicer-rendered plate thumbnail from `.3mf` / `.gcode.3mf` archives (`Metadata/plate_<N>.png`, updating automatically when switching plates) or embedded Base64 PNG/JPEG thumbnails from plain `.gcode` headers, with a click-to-enlarge lightbox.
- **On-Demand Interactive 3D View** — zero memory or GPU overhead until you click **3D View**. Streams and decimates extruded toolpaths (including `G2`/`G3` arcs) in the background Web Worker and renders a rotatable, pannable, zoomable WebGL preview (with automatic 2D Canvas fallback) colored by AMS slot and sliced live at your **Current Layer**.
- **3D Slicing Modes, Projection & Camera Presets** — switch between **Split** (printed layers + highlighted active layer + remaining ghost), **Remaining** (unprinted filament still to go), and **Printed** (completed layers only), toggle between **Perspective** and **Orthographic** projection, and jump to `Iso`, `Top`, `Front`, or `Side` camera presets.

### Interactive Filament Profile Chart
- Native HiDPI HTML5 `<canvas>` visualizing **remaining filament (g)** as a curve and **per-layer consumption (g)** as bars across the entire print.
- **Click or drag directly on the chart** (mouse or touch) to scrub through layers with zero lag.

### Spool Weight Margin Calculator
- Enter the **current gross spool weight** from a kitchen scale, select an empty spool preset (or enter a custom tare weight), and immediately see:
  - **Net Available Filament (g)**
  - **Surplus / Deficit (g)**
  - Status badge: **`SUFFICIENT`** (≥ 15g margin), **`TIGHT MARGIN`** (0–14.9g margin), or **`SHORTAGE`** (< 0g).
- **Custom Spool Manager** — add and delete your own weighed empty spools inline; saved automatically in browser `localStorage`.

### Large-File Performance & Diagnostics
- Streams **100 MB+ / 2M+ line** G-code files in 4 MB chunks inside a background **Web Worker** (with automatic main-thread chunked fallback if workers are restricted under strict `file://` policies).
- Collapsible **Parser Diagnostics** panel reporting layer marker source, total lines parsed, extrusion move count, detected vs. header layer counts, parsed densities, execution engine, and time estimation source.

---

## Quick Start

No build step, package manager, or server is required.

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/iso100/Filament-Remaining-from-Gcode.git
   cd Filament-Remaining-from-Gcode
   ```
2. **Open the app** directly in any modern browser (Chrome, Edge, Firefox, Safari):
   - Double-click `bambu_g_code_remaining_filament_calculator.html`, **or**
   - Serve locally if you prefer an HTTP origin:
     ```bash
     python -m http.server 8000
     ```
     Then visit `http://localhost:8000/bambu_g_code_remaining_filament_calculator.html`.
3. **Drop a `.gcode` or `.gcode.3mf` file** onto the page (or click **Load Sample Print** to test it out).

---

## Typical Mid-Print Workflow

1. **Load your sliced file** (`.gcode`, `.gcode.3mf`, or `.3mf` exported from Bambu Studio / OrcaSlicer). If the `.3mf` contains multiple plates, pick the active plate from the **Plate** dropdown.
2. **Set the Current Layer** shown on your printer's screen or Bambu Handy using the numeric input, range slider, `-10 / -1 / +1 / +10` nudge buttons, or by scrubbing the chart.
3. **Check Remaining Filament & Time** across the readout cards and per-slot table.
4. *(Optional)* **Weigh your spool** on a scale, enter the gross weight in **Spool Weight Margin**, and select the matching empty spool preset to confirm whether you have a surplus or shortage.
5. *(Optional)* Click **Start Realtime Tracking** and match your printer's speed mode (`Standard`, `Sport`, etc.) to watch remaining filament, layer progress, and finish time count down live.

---

## Built-In Empty Spool Presets

| Spool Preset | Empty Tare Weight | Notes |
| --- | ---: | --- |
| Bambu Reusable (no cardboard/NFC) | `210 g` | Default; weighed bare plastic halves |
| Bambu High-Temp (no cardboard/NFC) | `219 g` | Weighed bare plastic halves |
| Comgrow Plastic | `188 g` | Weighed empty |
| Elegoo Cardboard | `164 g` | Weighed empty |
| Kingroon Plastic | `139 g` | Weighed empty |
| Geeetech Plastic | `113 g` | Weighed empty |
| Bambu Reusable (w/ cardboard & NFC) | `250 g` | Standard reference |
| Bambu High-Temp (w/ cardboard & NFC) | `250 g` | Standard reference |
| Cardboard Spool (generic) | `200 g` | General fallback |

Click **`+ Add Spool`** in the Spool Weight Margin card to save additional weighed spools to your browser (`localStorage` key `bambu_custom_spools_v1`).

---

## Slicer & Printer Compatibility

- **Primary target:** **Bambu Studio** G-code and `.gcode.3mf` exports for Bambu Lab printers (H2D, X1C, P1S, P1P, A1, A1 Mini, single-spool and AMS / multi-material prints).
- **Also compatible with:** **OrcaSlicer**, **PrusaSlicer**, and **Cura** `.gcode` files via multi-format metadata, layer marker, and Z-height fallback detection.

---

## How It Works

All markup, styling, worker parsing logic, charting, and UI state live inside a single HTML file (`bambu_g_code_remaining_filament_calculator.html`).

### External Dependencies (CDN)
- [Tailwind CSS](https://tailwindcss.com/) (`cdn.tailwindcss.com`) — dark industrial UI styling
- [Google Fonts](https://fonts.google.com/) — `Inter` & `JetBrains Mono`
- [JSZip 3.10.1](https://stuk.github.io/jszip/) — client-side `.3mf` / `.gcode.3mf` extraction

### Streaming G-Code Parser
- Decodes `ArrayBuffer` input in **4 MB chunks** via `TextDecoder(..., { stream: true })` and `indexOf('\n')`, avoiding full-file string splits that can stall browser tabs on 100 MB+ files.
- Parses motion commands (`G0`–`G3` including `I`/`J` arc path lengths, `G4` dwells, `G28`, `G90`–`G92`, `M82`/`M83`, `T<n>`, `M620 S<n>`) with a fast `charCode`-based scanner instead of per-move regexes.
- Explicitly tracks Bambu Studio `; HEADER_BLOCK_*`, `; CONFIG_BLOCK_*`, and `; EXECUTABLE_BLOCK_*` markers while extracting filament metadata (`filament_density`, `filament_diameter`, `filament_type`, `filament_colour`, total weight/length, layer count, and estimated time).
- Ignores internal Bambu unload/virtual tool codes `≥ 32` (`T255`, `T1000`, `M620 S255`) and includes Layer 0 prime/purge lines in total filament accounting so totals match slicer headers.

### Layer Detection Precedence
1. Explicit Bambu Studio comments (`; layer num/total_layer_count: <N>/<T>`), `M73 L<N>`, or Cura 0-based `;LAYER:<N>` (converted to 1-based).
2. Layer-change counter markers (`; CHANGE_LAYER` / `;LAYER_CHANGE`) when no explicit layer markers exist.
3. Fast **Z-height fallback pass** grouping positive extrusion moves by distinct Z heights when zero layer markers are present.

### Time Estimation Hierarchy
1. **Piecewise `M73 R<min>` anchoring** — when `≥ 4` strictly decreasing `M73 R` remaining-time markers exist, anchors layer durations to them weighted by simulated per-layer kinematics.
2. **Header time calibration** — scales simulated move-speed layer durations to match the slicer's `; total estimated time:` / `; estimated printing time` / `;TIME:` header.
3. **Raw move-speed fallback** — uses simulated kinematics directly when neither `M73 R` nor header time is present.

### O(1) Interactive Scrubbing
After parsing, per-slot filament lengths and per-layer durations are precomputed into reverse suffix-sum arrays (`suffixMm`, `suffixSec`). Scrubbing across hundreds or thousands of layers and ticking 1-second realtime updates execute in constant time without re-summing layers.

---

## Known Limitations

- **AMS firmware purge / flush waste:** Printer-side filament cuts and purge routines executed by firmware (rather than emitted as standard `G1 E` moves in G-code) can cause minor variance between computed weight and Bambu Studio's flushed total. The Sanity Check card highlights any discrepancy.
- **Dual-nozzle mixed-density prints:** On dual-nozzle machines (e.g., H2D), complex mixed-density tray transitions (`M620 S` vs. `T` nozzle switches) may show minor per-slot attribution differences.
- **CDN assets:** Tailwind CSS, JSZip, and Google Fonts load from public CDNs, so an internet connection is needed when opening the page (G-code parsing itself still runs 100% locally).

---

## Privacy & Offline Notes

- **Zero uploads, zero telemetry:** Every `.gcode` and `.3mf` file is read and parsed exclusively inside your browser's memory. No file data is ever transmitted to any server.
- **Local persistence only:** Custom empty spool presets are stored solely in your browser's `localStorage` (`bambu_custom_spools_v1`).

---

## Repository Structure

```text
.
├── bambu_g_code_remaining_filament_calculator.html   # Complete single-file application (UI, canvas chart, Web Worker parser)
├── antigravity_repo_memory.md                        # Project architecture & parser invariants reference
└── README.md                                         # Project documentation
```

### Development Notes
- The embedded Web Worker lives inside `<script id="gcode-worker" type="javascript/worker">` (not inside a JavaScript template literal) so regex escape sequences (`\d`, `\s`, `\b`, `\r`, `\n`) are preserved verbatim.
- No build toolchain is required — edit `bambu_g_code_remaining_filament_calculator.html` directly and reload your browser to test changes.
