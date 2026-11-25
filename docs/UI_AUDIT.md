# F13LD.noise — UI audit (stage 1)

Branch `ui-refresh`, 2026-11-25. Read-only: no code changed.
Screenshots: `docs/ui-audit/` (Playwright, local Chrome, swiftshader, DPR 1).

| File | What |
|---|---|
| `desktop.png` | 1440×900, simplex default |
| `desktop-cellular.png` | cellular: distance + jitter rows appear |
| `desktop-veined-half-clip.png` | veined, half-solid, X clip; shows the narrow fractal sliders (F6) |
| `desktop-homog.png` | after Run homogenization (32³): metric cards, Zener card, ellipsoid |
| `desktop-panel-end.png`, `desktop-viewmenu.png`, `desktop-help.png` | panel scrolled to end, view menu open, help drawer open |
| `phone.png`, `phone-panel-end.png`, `phone-viewmenu.png`, `phone-help.png` | 390×844, same states |
| `w700.png`, `w1024.png` | breakpoint checks |

## 1. Current state

- **Version:** v0.12.0 (`.fh-version` line 125; `meta.version:'0.12.0'` line 1843). Noise revision 2 (`NOISE_REV` line 752).
- **Structure:** one `index.html`, 2320 lines.
  - `<style>` 7–95 (hand-written hex colours, no tokens).
  - Markup 97–351: header, `#cw` viewer (canvas, axis canvas, status, clip pills, indicators, quality overlay), `#panel` (one scrolling column: noise field, axis scaling, scaffold geometry, homogenization, export).
  - App `<script>` 353–1913. Contains F13LD-SHADE (356–403) and F13LD-VIEW (404–473), both byte-identical across tools (CLAUDE.md).
  - Help drop-in v1.1: `#f13h-theme` 1923, `#f13h-style` 1940, `#f13h-script` 2032–2273.
  - Queue client loader 2276–2318 (`F13LDQueue.mountButton`, `tool:'f13ld.noise'`, `alert()` fallback).
  - No `script#liquid-ui`, `#f13ui-style`, `#f13ui-wire`, `#f13-recipe-import`.
- **Layout:** stacked. `#container` max-width 1100 px, `height:100vh`. Viewer on top (`flex:1`), panel below (`max-height:52vh`, scrolls). At 1440×900 the viewer is 1072×354 and the panel scrolls (547 px content in 467 px).
- **Renderer** (`Raymarcher`, 822–1305): WebGL2.
  - The normalized field is baked into a 3D texture (RG8) by a per-noise-type bake shader, a few slices per frame (`_stepBake`, budget `BAKE_BUDGET`).
  - One generic march shader (640-step cap, `MARCH_STEPS` baked into the loop) reads the texture.
  - Center, half-width, topology, flip and clip are march uniforms.
  - Field settings (type, frequency, scales, octaves, …, seed) re-run a CPU prepass (normalization + step bound) and a re-bake, debounced 300 ms (`regenerate` 1516).
- **Export** (`buildExportJSON` 1806):
  ```
  { meta:{version:'0.12.0', tool:'noise-scaffold-explorer', timestamp, preset:<noise_type>},
    surface:{type:'noise', noise_type, noise_rev:2, frequency, scale_x/y/z, center, half_width,
             topology('solid'|'sheet'), octaves|null, lacunarity|null, gain|null, warp_strength|null,
             distance_metric|null, jitter|null, vein_turbulence|null, vein_frequency|null, seed,
             norm_min, norm_max, curl_step|null, potential_scale|null},
    geometry:{offset, cell_scale(1/frequency), mode('shell'|'half'|'solid'), half_invert,
              wall_thickness, pipe_radius:null, phase_shift:null, gradient:{enabled:false}},
    homogenization?:{grid, E_solid_GPa, poisson, volume_fraction, Ex/Ey/Ez_GPa, Gxy_GPa, nu_eff,
                     anisotropy, surface_complexity:null, method:'MIL-HS', note} }
  ```
  **`meta.tool` = `noise-scaffold-explorer`. Never rename it.** Lab and Mesh route on it. The queue client is passed `tool:'f13ld.noise'` separately (line 2299); leave both as they are.
- **Tests:** `tests/gpu-parity.js` uses `getParams`, `currentQuality`, `onQualityChange`, `raymarcher.setParams/.bake/.hasField/.viewKey/.readField`, `DeterministicNoise.sample`. The F13LD.sweep parity harness slices this file by the markers listed in CLAUDE.md. All of these must survive.

**Runtime (Playwright):**

| | 1440 | 1024 | 700 | 390 |
|---|---|---|---|---|
| Horizontal scroll (page / panel) | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| Page errors | 0 * | 0 | 0 | 0 |
| Help (i) | 16 | 16 | 16 | 16 |
| Visible text < 11 px | 105 elements | 105 | 105 | 105 |
| Visible controls < 44 px | 38 | 38 | 38 | 38 |

\* No JS errors. But the first WebGL context in a freshly launched Chrome was lost within 0.6 s (`CONTEXT_LOST_WEBGL`) on 3 of 3 runs, and the page showed "GPU reset — reload page to recover". A second page in the same browser worked every time. This may be swiftshader start-up only; check on a real GPU. The tool has no `webglcontextrestored` path (1324).

## 2. Findings

Severity: H = blocks the standard or loses data, M = visible defect / rule break, L = polish.

| # | Issue | Where | Sev | Rule |
|---|---|---|---|---|
| F1 | Stacked layout, all groups in one scrolling column; viewer only 354 px tall at 1440×900; 1100 px max width leaves the sides empty | 10, 11, 21, 163–350 | H | Layout: one focus per screen; lesson 6 |
| F2 | No liquid widgets; native selects, ranges, number fields, pill buttons | 168–347 | H | Goal: controls; lesson 5 |
| F3 | Hex colours everywhere, inline styles in markup and JS (`onTopologyToggle` writes colours inline 507–509; `displayHomoResults` builds cards with inline hex 1763–1777); no OKLCH tokens | 7–95, 316–345, 502–510, 1763 | H | Colour: OKLCH tokens |
| F4 | Field-slider response > 400 ms: 300 ms debounce, then a synchronous CPU prepass of 10–397 ms (measured, 8 octaves: simplex 10, cellular 69, fbm 167, ridged 397, billow 90, warp 162, veined 99, curl 93, foam 56, strut 57 ms), then a multi-frame re-bake. Nothing changes in the view while the slider moves | 1516–1523, 1166–1176, 765–800 | H | Interaction: respond within 400 ms |
| F5 | Exported homogenization goes stale: `lastHomogResult` is never cleared when the geometry changes, so a later export (and Mesh/Lab/Queue hand-off) carries results for an older shape | 1697, 1846–1856 | H | Recipe contract (results must not travel with the wrong state) |
| F6 | Type-specific rows are shown with `style.display='block'`. This breaks the `.sc-group` flex row: label, track and value flow inline and the track shrinks to ~120 px (visible in `desktop-veined-half-clip.png`) | 1484–1493 | M | Layout: chunking, forgiving input |
| F7 | Canvas resized between tiers (`dpr × 0.55` while moving, full when idle); context created without `antialias:false` | 1260–1262, 827 | M | Lesson 2 |
| F8 | Render loop runs every frame forever (53 rAF/s idle measured); the stiffness glyph loop also runs forever once a homogenization has run and spins 0.003 rad/frame regardless of Reduce Motion | 1290–1304, 1656, 1687 | M | Lesson 2 (loop sleeps); Motion: Reduce Motion |
| F9 | Text below 11 px: section labels 10 px, `.fh-version` 10 px, overlays 10 px, metric labels 10 px, help tags 8–9 px | 16, 18, 26, 54, 68, 322–334, 2004–2024 | M | Type scale 11/13/15/20/28 |
| F10 | Contrast: `#555` on `#06080f`/`#111118` = 2.5–2.7 (status, indicator labels, metric labels, Low/Med/High); `.field-note` `#5a5a70` = 2.8; `.fh-version` `#2a3a2a` = 1.66; warning line `#444` = 1.93; tool name `#712B13` = 1.96 | 13, 16, 20, 54, 59, 68, 120, 345 | M | Contrast ≥ 4.5 / 4.5 / 3 |
| F11 | Targets < 44 px: clip pills, quality buttons, topology pills, flip button, selects (~22 px), number fields, range thumbs 26 px, (i) 14 px, view button, header pills | 16, 31, 36, 38, 43–44, 94, 1952 | M | 44 px hit areas |
| F12 | Symbol glyphs as icons: `⬡ Mesh`, `▦ Lab`, `⊕ Queue`, `◐` flip glyph, `⚠`, `✓` in the export label, `×` close, `◐ view` | 123, 124, 282, 345, 1888, 2163, 2288; 432 (F13LD-VIEW) | M | Icons: drawn SVG only |
| F13 | Overlays collide: `#status` and the clip pills both sit at bottom-left 10 px (error text runs under the pills); the view menu (`top:64px`) overlaps the PREVIEW indicator pill | 13, 140, 1389, 14 | M | Layout |
| F14 | Glow on slider thumbs (`box-shadow` 6 px cyan) and help trigger hover | 31–32, 1950 | L | Lesson 8 |
| F15 | Header: Queue / Mesh / Lab are three pills (two rows on phone); no Recipe menu; queue offline fallback uses `alert()` | 122–124, 80–91, 2306 | M | Recipe menu; shared header message |
| F16 | Homogenization results: "Zener A" card shows `aniso` (E max / E min, 1.704 in the screenshot) while the bar beside it shows a different "A =" (the cubic Zener ratio from the compliance, 0.805). Same name, two numbers | 1775, 1579–1593 | M | Wording |
| F17 | Zener card stretches to the square ellipsoid's height (~400 px mostly empty at 1440) | 319–343 | L | Layout |
| F18 | Help gaps: the noise-field card lists 7 types (omits Veined, Foam, Strut); no cards for seed, cell jitter, vein turbulence, vein frequency, flip side, view menu; E_s, ν, Run and Export have cards but no (i) | 2055, 2042–2139 | L | Lesson 7 |
| F19 | `@import` of Exo 2 placed after other rules, so the browser ignores it; header font falls back | 60 | L | Type |
| F20 | `100vh`, no `dvh`, no safe-area insets | 10, 1970 | M | Layout: dynamic viewport units |
| F21 | Range sanitizing: native ranges snap to `step` (frequency 0.01, scales 0.05, gain 0.05, jitter 0.05, …). A recipe value off the step changes on import | 192–295 | M (import) | Recipe: clamp with warning |
| F22 | Page title "Noise Scaffold Explorer"; header says NOISE | 6 | L | Wording |
| F23 | `surface.topology` exports `'sheet'` for half-solid (only `geometry.mode` is right). Keep it byte-identical; import must read `geometry.mode` | 1819 | L | Export byte-identical |

## 3. Proposed section map

Same four sections as TPMS, in workflow order. One section at a time: rail on desktop, tab bar on phone. Icons are kit drawn icons (`surface`, `volume`, `cell`, `analyze`).

| Section (icon) | Group | Controls (visible at once) |
|---|---|---|
| **Field** (`surface`) | Noise | noise type (dropdown, grouped), seed |
| | Type settings (only the active type's rows) | cellular / foam / strut: distance, cell jitter · fbm / ridged / billow: octaves, lacunarity, gain · warp: + warp strength · veined: + vein turbulence, vein frequency · curl: curl step, potential scale. Max 7 rows on screen (veined) |
| | Notes | `#warpNote`, `#detailNote` (unchanged logic) |
| **Volume** (`volume`) | Topology | Sheet / Half-solid / Solid (segmented), flip side (toggle, half-solid only) |
| | Level | center, half-width (sheet / solid only) |
| **Cell** (`cell`) | Size | frequency |
| | Axis scaling | scale X, scale Y, scale Z |
| **Analyze** (`analyze`) | Inputs | grid (dropdown), E_s, ν (number fields), Run (progress button) |
| | Results | metric cards (7), Zener bar, stiffness ellipsoid, homogeneity note |
| | Hand-off | Export JSON |

Viewer overlays: clip X/Y/Z (radio, top-left), the view menu (shared F13LD-VIEW, toggles), status, and quality if kept (see Decisions).
Header: help, Recipe menu (Open recipe…, Export JSON, Queue, Choose queue…, Mesh, Lab), version, tool icon.
Badges: Analyze gets the results badge; mark it stale (amber dot) when the geometry changes after a run.

Why frequency sits under Cell: it is the cell-size dial (`cell_scale = 1/frequency` in the export) and pairs with the per-axis scales, like TPMS's Cell section. If Matt prefers it beside the noise type, Field grows to 8 rows for veined.

## 4. Control → widget map

Grep: `<select` 3, `type="range"` 16, `type="number"` 2, static `<button` 14, static checkboxes 0. Runtime (Playwright DOM count): 5 checkboxes and 2 buttons (F13LD-VIEW), help trigger + 16 (i) + close, queue main + caret (or `#f13ldq-fallback`).

**Total: 35 static controls + 27 injected = 62.** Of these, 44 are mapped to widgets or the Recipe menu. 18 stay native: 2 number fields, help trigger, 16 (i), help close. The view-menu reset counts with the view menu.

| # | Control | Type | Widget | Notes |
|---|---|---|---|---|
| 1 | `#noiseType` | select (10) | `dropdown` (CONFIG.selects) | `relabel` into two groups: Smooth (simplex, fbm, ridged, billow, warp, veined, curl), Cellular (cellular, foam, strut). Keep `onchange="onNoiseTypeChange()"`. Its previous sibling must stay the section label (help `titleBefore`) |
| 2 | `#distanceMetric` | select (3) | `dropdown` compact | Short labels: Euclidean / Manhattan / Chebyshev. A segmented would need a select-backed variant the template lacks |
| 3 | `#homoGrid` | select (3) | `dropdown` compact | 32³ / 48³ / 64³. Currently label-wrapped; move into its own `.sc-group` row with a `<label>` so the help anchor still resolves |
| 4 | `#jitter` | range 0–1 / 0.05 | `slider` | |
| 5 | `#frequency` | range 0.01–1 / 0.01 | `slider` | |
| 6 | `#seed` | range 0–999 / 1 | `slider` | Integer format; typed value is the main use (tap value) |
| 7–9 | `#scaleX` `#scaleY` `#scaleZ` | range 0.25–4 / 0.05 | `slider` | detent at 1.00; format `×` |
| 10 | `#octaves` | range 1–8 / 1 | `slider` | detents 1…8 |
| 11 | `#lacunarity` | range 1.5–3 / 0.1 | `slider` | detent 2.0 |
| 12 | `#gain` | range 0.1–0.9 / 0.05 | `slider` | detent 0.5 |
| 13 | `#warpStrength` | range 0–3 / 0.1 | `slider` | |
| 14 | `#curlStep` | range 0.05–0.5 / 0.01 | `slider` | |
| 15 | `#potentialScale` | range 0.5–3 / 0.1 | `slider` | detent 1.0 |
| 16 | `#veinTurb` | range 0–8 / 0.1 | `slider` | |
| 17 | `#veinFreq` | range 1–8 / 0.1 | `slider` | |
| 18 | `#isoLevel` | range −1–1 / 0.01 | `slider` | detent 0; label "center" |
| 19 | `#thickness` | range 0.01–0.5 / 0.01 | `slider` | label "half-width" |
| 20 | `#homoEs` | number | native | No number widget in the kit (TPMS keeps `#Es` native). 44 px tall, `inputmode=decimal`, own `.sc-group` row |
| 21 | `#homoNu` | number | native | As above |
| 22–24 | `#btnSheet` `#btnHalf` `#btnSolid` | button group | `segmented` (CONFIG.segmented) | `current:()=>topoMode`. App sets inline `style` only, so `syncOn:['style']`, or stage 2 toggles `.active`/`aria-pressed` |
| 25 | `#flipBtn` | button (state) | `toggle` (CONFIG.switches) | Stage 2 adds `role=switch` + `aria-checked` driven by `halfInvert`; drop the `◐` glyph |
| 26 | `#runHomoBtn` | button | `progressButton` (CONFIG.run) | Runs synchronously; call `F13UI.onAnalyze` on finish; stale badge on geometry change |
| 27 | `#exportBtn` | button | Recipe menu "Export JSON" + plain 44 px button at the end of Analyze | Keep the id (CONFIG.recipe.exportBtn). The "(+ homog)" label and its colour swap move to tokens |
| 28 | Mesh `.fh-mesh-btn` (`openInMesh`) | button | Recipe menu item `mesh` | Removed from header |
| 29 | Lab `.fh-mesh-btn` (`openInLab`) | button | Recipe menu item `lab` | Removed from header |
| 30–32 | `#clipPillX/Y/Z` | button group | `radio` sm, `allowNone` (CONFIG.clip) | `get:()=>clipState.axis`, `set:n=>onClipPill(n)`; pills stay hidden for the help `into:'#clipOverlay'` anchor |
| 33–35 | `#btnQLow/Med/High` | button group | `segmented` sm, or removed | See Decisions. Help anchor `into:'#qualityOverlay'` |
| 36–40 | F13LD-VIEW checkboxes (5) | checkbox | `toggle` sm (`viewMenu:true`) | Block stays byte-identical; the wire mounts over it |
| 41 | F13LD-VIEW `◐ view` button | button | wire restyles (drawn icon) | The glyph lives in the shared block; change it in all tools or cover it from the wire |
| 42 | F13LD-VIEW reset | button | native, restyled | |
| 43–44 | `.f13ldq-main`, `.f13ldq-caret` (or `#f13ldq-fallback`) | button | Recipe menu `queue` / `choose` | Client mounting API unchanged; buttons hidden, clicked by the menu |
| 45 | `.f13h-trigger` | button | native, drawn icon | Help engine |
| 46–61 | `.f13h-i` ×16 | button | native | Count must stay 16; enlarge hit area to 44 px without changing the 14 px visual |
| 62 | `.f13h-close` | button | native, drawn icon | |

Cross-check: Playwright counted `select` 3, `input[type=range]` 16, `input[type=number]` 2, `input[type=checkbox]` 5, and 36 `<button>` at 1440 (14 static, plus 22 injected: 16 (i), trigger, close, view, reset, queue main, caret). That matches the table.

## 5. Render cost

- **Shaders:**
  - March: compiled once in the constructor (`_compileMarch` 1140).
  - Bake: one program per noise type (per type + metric for Worley types), compiled with `KHR_parallel_shader_compile` and cached (`_bakeProgram` 1147).
  - Stiffness glyph: recompiled once per homogenization run (`rebuildStiffnessShader` 1660, literals baked in).
- **Compile call sites:** `Raymarcher._compile` (1114), called from `_compileMarch` (constructor only) and `_bakeProgram` (first use of a type or metric). Also `mkSShader` / `rebuildStiffnessShader` (once per Run).
- **Recompile per slider tick: no.** Measured over 31-step drags of center, half-width, frequency and octaves: 0 compiles during the drag, handler ≤ 1 ms. The 4 compiles seen after the debounce were the initial bake programs finishing (async). The first switch to a new noise type links one program; switching back is cached.
- **The real per-tick cost is the field path (F4), not compiles.** Each field change (debounced 300 ms) runs a synchronous 32³ prepass plus a 20³×4 step-bound pass (10–397 ms), then a re-bake over several frames.
- **Frame cost:** a full-resolution frame at 1070×352, DPR 1, 144³ bake takes 38–123 ms in swiftshader. Compare ratios only.
- **Current tiers:**
  - "Quality" Low/Med/High is the **bake resolution** (96³ / 144³ / 192³), not march steps.
  - While interacting, the canvas is resized to 0.55× (DPR ≤ 1.5) and full size when idle.
  - March steps are fixed (640 cap, adaptive step size).
- **Loop:** continuous rAF (53 calls/s idle); draws only when `_dirty`. The stiffness loop is continuous after the first Run.

**`render-quality.md` changes for noise:**

1. Uniforms. Already true for the march. Add a compile counter (`drawStats.compile`) and assert 0 compiles on drag. Make the step cap and hit threshold uniforms (the loop bound stays a constant; break at `uSteps`).
2. Tiers.
   - Fixed drawing buffer (CSS × min(DPR, 2)), `antialias:false`.
   - Interactive frames into `lowFB` at adaptive scale 0.4–0.85, ~160 steps, blit LINEAR.
   - Remove the resize in `render()` (1260–1262).
   - `preserveDrawingBuffer:true` is used by `F13LD_snapshot`; keep it or snapshot from the rest buffer.
3. Rest frame in strips via scissor/viewport. The march uses `gl_FragCoord` and `res`, so strips need no shader change.
4. On-demand loop.
   - Sleep when nothing is dirty, no bake is pending and auto-rotate is off.
   - The stiffness glyph draws on change, spins at ≤ 30 fps on screen, pauses while the main view moves, and respects Reduce Motion.
5. Noise-specific: field-slider feedback (F4). Options, all of which keep the export math unchanged:
   - (a) While a field slider moves, bake at 64³–96³ with the last normalization, then do the exact prepass and full bake at rest.
   - (b) Move the prepass to a worker.
   - (c) Leave as is.

   `buildExportJSON` already recomputes the exact prepass when the key differs, so the export stays exact. `tests/gpu-parity.js` must keep reading a full bake at rest.
6. Context loss: add `webglcontextrestored` (rebuild programs, re-bake) instead of "reload page".

## 6. Recipe import

**`TOOL`:**
- `id:'noise-scaffold-explorer'` (already in the template's LEGACY map).
- `name:'F13LD.noise'`.
- `label:()=>noise type label`, e.g. "Ridged FBM".
- `looksLike: r.surface && r.surface.type==='noise'`.

**Versions seen in git history (`meta.version`):**
- `1.0.0`: Apr 2026, first builds. No scales, no jitter/seed/veined, `smoothing`.
- `0.9.0`: adds half mode and `half_invert`.
- `0.9.1`: adds jitter, veined, seed, then `norm_min/max`.
- `0.12.0`: `noise_rev:2`; `smoothing` dropped.

The generic check warns when `parseInt(version) > TOOL.major`. Early recipes say `1.0.0`, so set `major:1`, or the oldest recipes get a false "made by a newer version" warning. Gate on `surface.noise_rev` instead: refuse a revision > 2.

**`plan(r, warn)`:**
- `noise_type`: one of 10 values, otherwise refuse. Missing → `meta.preset`.
- `frequency` 0.01–1; `scale_x/y/z` 0.25–4 (missing → 1).
- `center` −1…1 (fallback `geometry.offset`); `half_width` 0.01–0.5 (fallback `geometry.wall_thickness`).
- Topology from `geometry.mode` (`shell`→sheet, `half`, `solid`), falling back to `surface.topology`. `half_invert` boolean.
- Type settings: octaves 1–8 (integer), lacunarity 1.5–3, gain 0.1–0.9, warp 0–3, distance enum, jitter 0–1, vein turbulence 0–8, vein frequency 1–8, curl step 0.05–0.5, potential 0.5–3. `null` → keep the current value.
- `seed` 0–999 integer (missing → 0).
- Clamp with a warning. Snap to each range's step with a warning (F21), because native ranges round anyway.
- No `noise_rev` (revision 1): import, and warn "Made with noise revision 1: the shape here and in new exports uses revision 2". Re-export writes `noise_rev:2`. Confirm the wording with Matt.
- `smoothing` ≠ 0: warn "Smoothing was removed in v0.12; ignored".
- Ignore: `norm_min/max` (recomputed), `cell_scale` (derived), `pipe_radius`, `phase_shift`, `gradient`, `timestamp`, unknown keys.

**`apply(P, warn)`:** no setters exist; drive native inputs and handlers in this order:
1. Stub `regenerate` for the batch.
2. `#noiseType.value` + `updateControlVisibility()`.
3. `#distanceMetric.value`.
4. Each range: `.value` + `onParamChange(el, displayId)`. Display ids: jitter→`jitterValue`, frequency→`freqValue`, seed→`seedValue`, scaleX/Y/Z→`scale?Value`, octaves→`octavesValue`, lacunarity→`lacunarityValue`, gain→`gainValue`, warpStrength→`warpValue`, curlStep→`curlStepValue`, potentialScale→`potScaleValue`, veinTurb→`veinTurbValue`, veinFreq→`veinFreqValue`, isoLevel→`isoValue`, thickness→`thicknessValue`.
5. `onTopologyToggle(mode)`; `onFlipHalf()` if `halfInvert` differs.
6. Clear homogenization: `lastHomogResult=null`, hide `#homoResults`, reset the export label.
7. Restore `regenerate` and call it once.

**Exclude:** the whole `homogenization` block. Its E_s, ν and grid are analysis inputs; restore them or not (Decision). The round-trip compare ignores `meta.timestamp` and `homogenization`. `norm_min/max` must match after the rebuild; they are deterministic from the parameters.

View-only state (quality, clip, view menu) is not in the recipe and is not touched.

## 7. Help system

- **Help (i) count: 16** (all widths).
- **Anchors that must survive:**
  - `ROW_SEL='.sc-group'`; each row needs a `<label>`.
  - `into:'#qualityOverlay'`, `into:'#clipOverlay'`.
  - `titleBefore:'#noiseType'`: the select's previous element sibling gets the (i).
  - `row:` `#distanceMetric`, `#frequency`, `#scaleX`, `#octaves`, `#lacunarity`, `#gain`, `#warpStrength`, `#curlStep`, `#potentialScale`, `#btnSheet`, `#isoLevel`, `#thickness`, `#homoGrid` (label-wrapped today).
  - Engine classes and ids: `.f13ld-header` (drawer alignment), `.fh-right` (trigger insertion), `.f13h-*`, card ids `f13h-card-<id>`.
- Cards without anchors: `es`, `nu`, `run`, `export`.
- **"Show" button** (lesson 7): map card → control for `CONFIG.helpTargets`. If quality becomes automatic, the `quality` card's anchor and wording change (TPMS did this: "render quality · automatic").
- Rows hidden by noise type (octaves, warp, …) keep their (i). "Show" for a hidden row must switch type or say it applies to other types.

## 8. Accent colour (to confirm with Matt)

| Colour | Hex | OKLCH | Used for |
|---|---|---|---|
| cyan | `#22d3ee` | 0.797 0.134 211.5 | slider thumbs, focus, help accent, ready dots, active quality, **X axis / X clip** |
| violet | `#7c6ff7` | 0.623 0.196 283.4 | active topology pill, Run button, export-with-homog |
| coral (family) | `#ea7050` | 0.684 0.159 35.7 | surface colour in the march shader ("NOISE family color", 1106) |
| rust | `#712B13` | 0.386 0.105 38.5 | tool name, tool icon stroke |
| green | `#18f370` | 0.843 0.232 149.3 | section labels |
| magenta / yellow | `#e879f9` / `#facc15` | — | Y / Z axes |

Amber `#F59E0B` (brief table) appears only as fallback defaults inside the shared help CSS. It is not a noise colour.

**Recommendation: noise coral, `oklch(0.76 0.15 38)`** (≈ `#ff8c68`). It is the family colour (`#ea7050`, hue 36) lifted to the kit's accent lightness band and set beside lime (0.88 0.19 125) and aqua (0.84 0.14 200).

Reasons:
- It matches the rendered part and the tool icon.
- Cyan collides with the X-axis colour, with the clip pill, and with grain/bundle (also cyan).

Watch-outs:
- The kit's badge accent defaults to coral. It switches to amber when the main accent is near coral, so the stale badge is still distinct.
- Cut-face X tint stays cyan.

Alternative: keep cyan as aqua `oklch(0.84 0.14 200)`.

## 9. Risks

- **Field-slider feel (F4)** is the biggest gap and is outside the compile rule. Widgets alone will not make field sliders feel live. Any interactive-bake shortcut must leave `DeterministicNoise`, `noiseGLSL`, the normalization and the export untouched (CLAUDE.md: any field change is a new noise revision across five repos).
- **Byte-identical export:** `surface.topology` quirk (F23), `seed` read from the range, `norm_min/max` from the live raymarcher. The wire must keep native inputs as the state source. A slider widget writing a value off the range step would be re-snapped by the native input, which is fine. A widget that bypasses the input would not be.
- **Stale homogenization in exports (F5):** fixing it changes what gets exported after a geometry edit (the block disappears). It is a behaviour change, so it needs Matt's OK.
- **Shared blocks:** the F13LD-VIEW `◐ view` glyph and checkbox markup are byte-identical across tools. Restyle from the wire, as TPMS did; don't edit the block in one tool.
- **Parity harness markers** (`var DeterministicNoise = (function() {`, `// ── Raymarcher`, `function seedToOffset(s){`, `function homoPrepass(params){`, `function buildExportJSON(){`) and the `gpu-parity.js` hooks must survive the restructure.
- **WebGL context loss** on first load in headless swiftshader (3/3). Unconfirmed on real GPUs; the tool can't recover without a reload.
- **Hidden-by-type rows:** the wire mounts sliders on rows that start `display:none`. The widgets must measure on show (TPMS sections hide rows too; check the slider `redraw` on visibility change).
- **Recipe versions:** `1.0.0` recipes predate `0.9.x`; a naive major check mislabels them.

## Decisions for Matt

- **Accent:** noise coral `oklch(0.76 0.15 38)`, or keep cyan (aqua)?
- **Sections:** Field / Volume / Cell / Analyze, with frequency under Cell (next to the axis scales). OK, or frequency under Field?
- **Quality Low/Med/High** (bake resolution 96³/144³/192³): keep as a small control in the viewer, move it into the view menu, or make it automatic (quick low bake while editing, full bake at rest)?
- **Field sliders:** show a quick low-resolution preview while dragging (option a), move the prepass off the main thread (b), or leave as is (c)?
- **Stale homogenization:** clear the results (and drop them from exports) when the geometry changes after a run? Recommended yes; it changes exports after edits.
- **Two "Zener A" values:** rename the card to "E max / E min" (or "anisotropy") so it no longer clashes with the Zener bar?
- **Help:** add cards for seed, cell jitter, vein turbulence, vein frequency and flip side, and fix the noise list? This raises the (i) count above 16, which the brief says must not change without your OK.
- **Recipe import:** restore E_s / ν / grid from a recipe's homogenization block (inputs only, not results)? Import revision-1 recipes with a warning, rather than refusing?
