# Project Memory — Bambu G-Code Remaining Filament Calculator

## Overview
A single-file, 100% client-side web application (`bambu_filament_calculator.html`) that analyzes Bambu Studio `.gcode`, `.gcode.3mf`, and `.3mf` files locally in the browser. It calculates remaining filament (grams & meters), remaining print time, estimated finish time, and spool weight margin from any active layer, plus a wall-clock **Realtime Tracking** mode.

## User Hardware & Workflow Context
- **Primary Printer:** Bambu Lab H2D (2x AMS HT, 2x AMS, AMS 2 Pro, dual active filament dryers on bypass ports).
- **Secondary Printer:** Bambu Lab X1 Carbon (1x AMS).
- **Common Materials:** ASA, ABS, PLA, PETG, PA6.
- **Weighed Empty Spools (without cardboard core or NFC tag):**
  - Bambu Reusable (bare): `210g` (default)
  - Bambu High-Temp (bare): `219g`
  - Comgrow Plastic: `188g`
  - Elegoo Cardboard: `164g`
  - Kingroon Plastic: `139g`
  - Geeetech Plastic: `113g`
  - Standard presets also included: Bambu Reusable w/ cardboard & NFC (`250g`), Bambu High-Temp w/ cardboard & NFC (`250g`), Cardboard generic (`200g`), plus user-saved custom spools persisted in `localStorage` (`bambu_custom_spools_v1`).

## Architecture & Stack
- **Single-file HTML app:** All markup, styles, Web Worker code, and app logic live in `bambu_filament_calculator.html` (no build pipeline or backend).
- **External CDNs (approved by user):**
  - Tailwind CSS (`cdn.tailwindcss.com`) with dark industrial palette (`#0f1115` bg, `#161920` surface, `#00AE42` Bambu green).
  - Google Fonts (`Inter`, `JetBrains Mono`).
  - JSZip `3.10.1` for extracting `Metadata/plate_*.gcode` from `.3mf` / `.gcode.3mf` archives.
- **Charting & 3D Preview:** Native HTML5 `<canvas id="profile-chart">` with `ResizeObserver`, HiDPI scaling, column downsampling, and direct pointer scrubbing; plus default embedded slicer thumbnails (`.3mf` `Metadata/plate_N.png` and plain `.gcode` `; thumbnail begin ... end`) with lightbox, and an on-demand zero-dependency WebGL1 (with 2D Canvas fallback) 3D toolpath preview synced to `currentLayer`.
- **Background Parsing:** Embedded in `<script id="gcode-worker" type="javascript/worker">`, launched via `Blob` URL with a `ping`/`pong` handshake before transferring the `ArrayBuffer`, and automatic main-thread chunked fallback if Web Workers are blocked (e.g., strict `file://` origins). Supports both default filament/time parsing (`createGcodeParser`) and on-demand 3D geometry extraction (`createGeometryExtractor`, `mode: 'geometry'`).

## Hard Rules & Parser Invariants (Do Not Regress)
1. **Keep Worker Code Out of Template Literals:** Never embed the Web Worker inside a JS backtick string—regex backslashes (`\d`, `\s`, `\b`, `\r`, `\n`) get stripped. Keep it in `<script id="gcode-worker" type="javascript/worker">`.
2. **Bambu Studio Block Ordering:** Bambu Studio writes `; HEADER_BLOCK_START`..`; HEADER_BLOCK_END` and `; CONFIG_BLOCK_START`..`; CONFIG_BLOCK_END` *before* `; EXECUTABLE_BLOCK_START`..`; EXECUTABLE_BLOCK_END`.
   - Track `inHeader`, `inConfig`, and `endedExecutable` separately.
   - Always extract metadata comments (`filament_density`, `filament_diameter`, `filament_type`, `filament_colour`, `total filament weight`, `total filament length`, `total layer number`, `total estimated time`) regardless of block.
   - Always clear `inHeader = false; inConfig = false; endedExecutable = false;` on `; EXECUTABLE_BLOCK_START`.
3. **Large-File Streaming Performance:** Real Bambu prints easily exceed 2M+ lines / 100MB+. Read in 4MB chunks via `TextDecoder(..., { stream })` + `indexOf('\n')`, and use charCode-based parsing for `G0`–`G3`, `G4`, `G28`, `G90`–`G92` instead of splitting the whole file or running per-move regexes.
4. **Layer Detection Precedence:**
   - Explicit markers first: `; layer num/total_layer_count: <N>/<T>`, `M73 L<N>`, Cura `;LAYER:<N>` (0-based → `+1`).
   - Counter fallback: `; CHANGE_LAYER` / `;LAYER_CHANGE` (only used if no explicit marker was seen).
   - Final fallback: Z-height pass (`runZFallbackPass()`) if zero layer markers exist but extrusion moves were found.
5. **Slot / Extrusion Accounting:**
   - Ignore internal Bambu tool/unload codes `>= 32` (`T255`, `T1000`, `M620 S255`).
   - Include Layer 0 (prime/purge lines) in `totalMm` so Sanity Check aligns with slicer header totals.
   - Precompute O(1) `suffixMm` and `suffixSec` arrays so scrubbing and realtime ticks never re-sum all layers.
6. **Time Estimation Hierarchy:**
   - Simulate per-layer kinematics (`G0`/`G1` linear, `G2`/`G3` arcs, `E`-only retracts/purges, `G4` dwells).
   - Anchor piecewise to strictly decreasing `M73 R<min>` markers weighted by simulated layer durations when `>= 4` anchors exist; otherwise calibrate simulated durations to header `; total estimated time:`; otherwise fall back to raw move speed.
7. **Canvas Layout:** Keep `#chartContainer` at a fixed height (`260px`) and call `requestAnimationFrame(() => drawChart())` after unhiding `#dashboard` so `clientWidth`/`clientHeight` are non-zero on initial render.

## Implemented Features (Current State)
- **File Ingestion:** Click-to-browse, dropzone, global window drag-and-drop overlay, `.gcode`/`.gcode.3mf`/`.3mf` parsing, multi-plate dropdown selector, parsing progress overlay, and a 250-layer multi-material **Load Sample Print** generator.
- **Model Thumbnail & On-Demand 3D View:** Automatically extracts embedded plate thumbnails from `.3mf` (`Metadata/plate_<N>.png`, etc.) or Base64 thumbnails from `.gcode` headers (`; thumbnail begin ... ; thumbnail end`) with click-to-enlarge lightbox. Clicking **3D View** extracts toolpaths on demand in the worker (with adaptive chord simplification + 2x stride compaction capped at 360k segments) and renders a rotatable/pannable/zoomable WebGL1 (or 2D fallback) preview with **Split (Printed + Ghost)**, **Remaining**, and **Printed** modes synced live to the Current Layer & Realtime Tracking.
- **Layer Navigation:** Numeric input, range slider, `-10 / -1 / +1 / +10` nudge buttons, and click/drag scrubbing directly on the profile chart.
- **Filament & Sanity Readouts:** Remaining (g & m), Already Used (g & m), Percent Remaining progress bar, Sanity Check vs. header weight (`<=5%` green, `<=15%` amber, `>15%` red), and editable per-slot diameter/density breakdown table.
- **Time Readouts:** Time Remaining, Estimated Local Finish Time (with `TODAY`/`TOMORROW`/date pill, refreshed every 15s), Current Layer Time, and Average Layer Time.
- **Realtime Tracking:** Anchored to `Date.now()` with 1s updates, smooth sub-layer interpolation across cards and chart, Bambu speed overrides (`Silent 50%`, `Standard 100%`, `Sport 124%`, `Ludicrous 166%`), seamless re-anchoring whenever the user manually adjusts the layer, and `visibilitychange` catch-up when returning from background tabs.
- **Spool Weight Margin:** Gross weight input, empty spool dropdown with built-in weighed presets, inline `+ Add Spool` / `Delete` custom spool manager (`localStorage`), Net Available, Surplus/Deficit, and `SUFFICIENT` / `TIGHT MARGIN` (<15g) / `SHORTAGE` status badge.
- **Diagnostics:** Collapsible footer reporting layer marker source, total lines parsed, extrusion move count, detected vs. header layers, parsed densities, execution engine (Worker vs. fallback), and time estimation source.

## Known Limitations / Potential Next Steps
- **Multi-material AMS flush waste:** Firmware-side purge/cut moves not encoded as standard `G1 E` moves can cause minor variance between computed weight and Bambu Studio's flushed total.
- **Dual-nozzle H2D per-AMS-slot grams:** For mixed-density dual-nozzle jobs, verifying exact `M620 S` tray transitions vs. `T` nozzle switches can be refined if needed.
- **Offline mode:** Currently uses CDN links for Tailwind, JSZip, and Google Fonts; only bundle locally if the user requests offline-only usage.