# F13LD.noise — UI refresh verification (stage 6)

Branch `ui-refresh` at `a15d99b`, compared with `main` (`b9fdd74`, v0.12.0). 2026-11-25.
Headless Chrome (Playwright, swiftshader, DPR 1 unless noted) on a shared machine. Timing numbers are for ratios only.
No application code was changed.

**Verdict: nearly ready, with two functional defects and one target-size failure to fix first.** Export, recipe import, render cost, layout and parity all pass. Fix before Matt's click test: (1) help "show" for controls hidden by the noise type, (2) the Recipe menu closing by itself, (3) the help (i) hit areas on slider rows.

## Checklist

| # | Item | Result | Evidence / counts |
|---|---|---|---|
| 1 | Page errors, desktop + phone | PASS | 0 page errors and 0 console errors at 390 / 700 / 1024 / 1440, and in every other run (export, recipe, stress, help, shots, no-WebGL, Reduce Motion) |
| 2 | Export JSON byte-identical to `main` (≥ 5 states) | PASS | **10 / 10** (timestamp aside). 8 states (default; fbm o6 lac 2.5 g .6 s42; cellular manhattan j .9 sx 2 half + flip; veined solid; curl sheet; warp seed 999 f 1; strut chebyshev f .01; billow o8), 1 mid-drag (preview on screen), 1 after homogenization at 32³. New page driven through widgets, `main` through native inputs. After an edit that follows a run, `main` keeps the stale `homogenization` block and the new page drops it; everything else is identical (decided change) |
| 3 | Every mapped control is a widget or justified native; no visible natives | PASS | Mounted: 16 sliders, 3 dropdowns, topology segmented, flip toggle, run button, clip radio, 5 view-menu toggles, Recipe menu, rail, tab bar. Quality buttons removed (decided). Native and visible by design: E_s, ν, help trigger, 20 (i), help close, view-menu reset. **0 visible native select / range / checkbox** over 72 type × section × width combinations |
| 4 | One section at a time; rail and tab bar in sync across the breakpoint | PASS | Exactly one `.sec` shown in all 72 combinations. Rail tap Cell at 1024 → 700: bar shows Cell. Bar tap Analyze at 700 → 1024: rail shows Analyze. 899 ↔ 900 px swap keeps the section. Arrow-down on the rail moves to the next section, bar follows |
| 5 | Help (i) count = 20; every "show" lands | PARTIAL | (i) = **20** at every width. 24 cards, 24 with "show"; **24 / 24 land** on their row (in view, on top, drawer closed) when the control is visible. **Fails:** for controls hidden by the current noise type or topology (12 cards), "show" flashes the whole section and shows no message (defect D1). Phone: "show" for clip opens the sheet over the clip radio (D5) |
| 6 | No horizontal scroll at 390 / 700 / 1024 / 1440 | PASS | Page, body and control column: 0 px over 72 combinations; no element past the viewport edge |
| 7 | No text under 11 px | PARTIAL | Before a run: 0. After a homogenization run: the result subscripts (E**x**, E**y**, E**z**, G**xy**, ν**eff**) are **9.17 px** (D4). Sizes in use: 11 / 13 / 15 / 20, plus 17 px in the shared F13LD logo |
| 8 | Targets ≥ 44 px | FAIL | Measured as the contiguous area that actually receives the hit, not the pseudo-element box. **13 slider-row (i)s: 31 × 20 px** (track above and below, slider to the right cover their 44 px box) (D3). Also: sheet handle 34 px tall, view-menu reset 54 × 31, (i) beside noise / distance / topology 39 × 44, grid (i) 44 × 35. Slider value buttons, dropdowns, segmented, toggles, rail, bar, Recipe items, E_s / ν: all ≥ 44 |
| 9 | Slider drag: 0 compiles, handler ≈ 0 | PASS | 6 sliders × 30 inputs (frequency, center, half-width, scale X, seed, octaves): **0 links**, handler median 0.2–0.3 ms (max 11–13 ms on a field slider tick, `main` max 5 ms). Real mouse drag on the frequency and center widgets: 0 links, `drawStats.compile` +0. Noise type change: 1 link the first time, 0 when switching back |
| 10 | Interactive vs rest timing vs `main`; idle 0 draws | PASS | See timing table. Idle 1 s: **0 draws, 0 glyph draws, 0 rAF** (`main`: 0 draws, 54–61 rAF/s) |
| 11 | Stall stress (300–1500 ms stalls, releases outside the window) | PASS | 12 rounds each on frequency, center and seed. Worst accent coverage of the slider canvas **7.6–8.2 %** (rest 1–4 %), never a full-canvas fill. dt 0–33 ms, no non-finite uniforms, native = widget value after each run. "grab" class stuck after a lost release on 2 of 3 sliders, cleared by the next pointer move |
| 12 | Field view of every liquid widget, rest + mid-motion (0.2×) | PASS | Rail, tab bar, segmented, sliders (incl. detent notches), flip toggle, clip radio, dropdown, run button, Recipe button and menu: smooth iso-lines, no seams or jumps, at rest and mid-motion (`verify-*-fieldview-*.png`) |
| 13 | Reduce Motion | PASS | `prefers-reduced-motion` emulated: squash and scale uniforms stay 1, slider bead scale 0.99–1.05 (normal 0.84–1.21; small tap pop remains, D9). Drag, rail, segmented all work |
| 14 | No WebGL: natives usable | PASS | `--disable-3d-apis`: no `html.f13w`, native select / ranges / buttons visible and drive the state (type, frequency, topology land in the export), fallback section tabs switch sections, header shows Queue / Mesh / Lab, status says "The 3D view needs WebGL2 — homogenization and export still work". 0 errors, desktop + phone |
| 15 | Recipe round-trip ≥ 60 + edge cases + entry points | PASS | **72 / 72** random states (7–8 per noise type; sheet 25, half 11, half + flip 13, solid 23), 0 warnings; E_s / ν / grid restored 72 / 72. Foreign tpms / grain / wave named and refused; untagged non-noise, array, no-meta refused; nothing changed on refusal. Rev-1 imports with warnings; rev 3 refused; newer major warns; unknown type refused; out-of-range and off-step clamped / rounded with warnings; non-number kept; unknown keys ignored; bad JSON, `.txt` file, non-recipe paste handled; file input, drop, paste and Undo all restore exactly; paste inside E_s ignored; widgets follow the import |
| 16 | Recipe menu by touch | PARTIAL | Opens by touch at 390 and 430; items Open recipe… / Export JSON / Queue (offline) / Mesh / Lab, all 44 px tall; Open recipe… opens the file chooser; Mesh opens `f13ld.mesh/?r=…`. **But** the menu closes by itself when the queue button mounts while it is open (D2) |
| 17 | `tests/gpu-parity.js` | PASS | 19 / 19 cases, file URL, quality low (96³): "PASS — the GPU preview bakes the same field the CPU exports" |
| 18 | Parity markers; SHADE / VIEW identical to the other tools | PASS | Each marker present once. F13LD-SHADE + F13LD-VIEW block md5 `3a445ed8b8ca` in noise (branch and `main`), tpms, grain, beam, wave, bundle, foam. `DeterministicNoise` and `noiseGLSL` identical to `main` |
| 19 | Header fits at 390 | PASS | One row, 48 px, right edge 389 px, no overflow |
| 20 | Design rules | PARTIAL | Tokens in OKLCH (tool CSS has no hex outside comments and the `#000` mask); help theme block still hex. No emoji or text glyph icons visible (`◐ view` and help `×` are font-size 0 under drawn icons; `×` remains as the scale unit "1.00×", a unit, not an icon). Motion ≤ 300 ms except the 1.4 s help "flash" highlight. Wording terse. Off-palette label "Lime edges" comes from the shared view block |
| 21 | Screenshots read | PASS | 55 `verify-*.png`, read; see list below |

## Timing vs `main`

Canvas fixed at 1000 × 400, DPR 1, swiftshader. Minimum over 3 rounds of the per-round median (machine shared, run with nothing else of mine running). `main` = default 144³ bake, interactive at 0.55× size; `main@192` = same bake size as the new page.

| | `main` | `main@192` | new |
|---|---|---|---|
| Interactive frame | 15.1 ms (0.55×, 640 steps) | 16.7 ms | **10.4** / 18.5 / 34.3 ms at scale 0.4 / 0.6 / 0.85 (160 steps) |
| Rest frame, one pass | 44.6 ms (blocks one frame) | 55.4 ms | 48.0 ms |
| Rest frame as shipped | 44.6 ms block | 55.4 ms block | **5 strips, longest 17.1 ms** (total 53.2) |
| Tier switch (interactive + rest) | 60.9 ms | 71.2 ms | 75.0 ms |
| Idle, 1 s | 0 draws, 54–61 rAF | 0 draws, 59–61 rAF | **0 draws, 0 glyph, 0 rAF** |
| Field slider tick → new field resident (simplex default) | 316–413 ms (300 ms debounce + prepass) | — | **8–59 ms** (preview bake) |
| Compiles per 30-tick drag | 0 | — | 0 |

The adaptive scale settles at 0.4 on swiftshader, so the interactive frame is about 1.5× cheaper than `main`. Longest blocking frame at rest is 2.6× shorter. The tier switch costs about 23 % more than `main` (rest is 640 steps at 192³), as stage 4 noted.

## Defects (ranked)

| # | Sev | Defect | Repro |
|---|---|---|---|
| D1 | M | **Help "show" for hidden controls flashes the whole section, with no message.** `script#f13ui-help-show` sets `F13UI.revealControl` (with the "This control shows for …" messages), but since the stage-6 re-vendor the wire initialises after DOMContentLoaded and overwrites it with the template version. `F13UI.revealControl.toString()` has no "shows for". Affects 12 cards: distance, jitter, octaves, lacunarity, gain, warp, vein turbulence, vein frequency, curl step, potential scale, flip, half-width | Simplex, sheet. Help → "octaves" card → show: the whole Field section flashes, header stays empty. Half-solid → "half-width" → show: whole Volume section flashes |
| D2 | M | **Recipe menu closes by itself** when the queue button changes while it is open. The wire's watch on `.fh-right` calls `W.recipe.setItems`, which closes the menu. Happens in the first ~2 s after load (offline fallback mounts after a 1.5 s retry; the real client mounting adds "Choose queue…" the same way). Seen on 3 of 4 fresh loads when tapped early (390, 430, 700); `verify-phone-recipe-menu.png` caught it half-closed | Load, tap Recipe within ~2 s: opens, closes ~0.3 s later. Deterministic: open the menu on a settled page, then `document.getElementById('f13ldq-fallback').remove()` → menu closes |
| D3 | M | **Help (i) on slider rows has a 31 × 20 px effective target.** The 44 px `::after` box is covered by the slider track above and below and the slider host to the right. The stage logs counted the pseudo-element size, not the area that receives the hit. Also sheet handle (34 px tall) and view-menu reset (31 px tall) | Desktop or phone, Field section: `elementFromPoint` 11 px below the frequency (i) centre hits `.lq-sl-track`, 16 px right hits `.f13w-slider` |
| D4 | L | Result subscripts 9.17 px (< 11 px minimum): E_x, E_y, E_z, G_xy, ν_eff labels | Analyze → Run homogenization; `sub` elements in the metric cards |
| D5 | L | Phone: help "show" for clip opens the sheet to full, which covers the clip radio; the flash lands under the sheet | 390 wide, help → clip → show |
| D6 | L | Interactive speckle on thin walls: single dark pixels along wall rims at scale 0.4 (`verify-render-int04-fbm-0.05.png` vs `-rest-`); a few at 0.85. Interactive frames have no shadows, so the tier switch visibly darkens the part. `verify-desktop-reduce-motion.png` (solid, caught on an interactive frame) also shows stair-stepped edges and short white streaks on the cut faces. Clears at rest. Mild | fbm, 6 octaves, half-width 0.05, orbit |
| D7 | L | Curl preview mis-scale is small at the defaults: preview norm max 9.35 vs exact 9.77; at curl step 0.3 norm min −0.10 vs −0.35. Covered area differs by 1.0–2.3 % of the frame, the same order as cellular (2.2 %) and fbm (1.1 %). Preview and exact look nearly the same (`verify-render-curl-preview.png` / `-full.png`). The "off by 3.2" of stage 4 did not reproduce at these settings | Curl, drag curl step; or `raymarcher.setParams(getParams(),{preview:true})` |
| D8 | L | Tier switch 75 ms vs `main` 61 ms (rest frame is 640 steps at 192³) | Timing table |
| D9 | L | Reduce Motion: the slider bead still pops to scale 1.05 on tap | Reduced-motion context, tap a slider track |
| D10 | L | Help "show" flash runs 1.4 s (a highlight, but over the 300 ms motion rule; not checked under Reduce Motion). Help theme `#f13h-theme` still uses hex colours. "Lime edges" label in a coral tool (shared view block) | — |

**Slider bead at max (asked by Matt).** Not a real overflow. At rest at 1.00 the bead's right edge is 1 px inside the slider host (desktop and phone). The bead (radius 9.5) is fatter than the track end cap (6.5), so it overhangs the track end by 3 px by design. Right after an app write (import, Undo) the spring overshoots: on the phone the bead edge reaches 7 px past the host at ~120 ms and is back by ~200 ms. The column has 16 px of right padding, so the bead is never clipped. `stage5-phone-import-undo.png` was taken mid-animation.

**Rev-1 warning (for Matt).** Shown as the note under "Imported FBM · Undo":

> Made with noise revision 1: the shape here and in new exports uses revision 2.

With `smoothing` ≠ 0 a second note follows: "Smoothing was removed in v0.12; ignored." Revision 3 or higher is refused with "This recipe uses noise revision 3; this version builds revision 2. Reload for the latest F13LD.noise." Possible plainer wording for revision 1: "Made with noise revision 1. Shown and exported as revision 2, so the shape may differ."

## Screenshots (`docs/ui-audit/`)

| File | What |
|---|---|
| `verify-desktop-{field,volume,volume-half,cell,analyze,analyze-end}.png` | Each section at 1440 × 900 (veined; analyze after a 32³ run) |
| `verify-phone-{field,volume,volume-half,cell,analyze}.png` | Same at 390 × 844, sheet full |
| `verify-{desktop,phone}-recipe-menu.png` | Recipe menu open (desktop full; phone caught closing, D2) |
| `verify-{390,430,700}-recipe-menu-settled.png` | Recipe menu settled after a second tap |
| `verify-{desktop,phone}-noise-dropdown.png`, `-viewmenu.png`, `-help.png` | Menus and help drawer open |
| `verify-{desktop,phone}-freq-max-rest.png`, `verify-phone-freq-max-drag.png` | Frequency bead at 1.00, at rest and dragged past the end |
| `verify-{desktop,phone}-fieldview-rest-{field,volume,analyze,recipe}.png` | Field view at rest |
| `verify-{desktop,phone}-fieldview-mid-{volume,toggle,sections,clip}.png` | Field view mid-motion, 0.2× |
| `verify-desktop-reduce-motion.png` | Reduce Motion |
| `verify-{desktop,phone}-nowebgl.png` | No WebGL fallback |
| `verify-render-{int04,int085,rest}-{simplex-0.15,simplex-0.03,fbm-0.05}.png` | Interactive (scale 0.4 / 0.85) vs rest frames, thin walls |
| `verify-render-curl-{preview,full}.png` | Curl preview bake vs exact bake |

## Re-verify after the defect fixes (4ecbd45)

Branch `ui-refresh` at `4ecbd45` (round-3 kit re-vendor + D1–D4 fixes), against `main` (`b9fdd74`), stage 5 (`dc526ab`) and the first-verify build (`a15d99b`). 2026-11-25, same rig (headless Chrome, swiftshader, DPR 1). No application code changed.

**Verdict: not ready for Matt's click test yet.** D1, D2 and D4 are fixed, and so is the slider-row (i) part of D3. But the new 44 px sheet-handle hit area now takes taps from the phone controls just above the sheet (R1). One CSS fix, then a short re-check.

### Original defects

| # | Status | Evidence |
|---|---|---|
| D1 help "show" on hidden controls | **Fixed** | Default state (simplex, sheet): 11 hidden-by-type cards each show "This control shows for …". **0 section flashes**, desktop + phone. Half-width is hidden only in half-solid, so it was not in the hidden set here |
| D2 Recipe menu closes itself | **Fixed** | 12 fresh loads at 390 / 430 / 700 / 1440, menu tapped as soon as it mounted (2.0–4.8 s on the busy machine, so not 0.5 s). It stayed open 5 s on **12 / 12**. In 6 of them the queue item changed (Queue → Queue (offline)) while the menu was open. Deterministic check: remove `#f13ldq-fallback` with the menu open → still open (desktop + phone) |
| D3 targets | **Partly fixed** | Slider-row (i): 0 under 44 effective on desktop and with the sheet full (was 31×20). View reset 66×50 effective; sheet handle 44 tall. **But** see R1 and R2 |
| D4 result subscripts | **Fixed** | 11 px at 390 / 700 / 1024 / 1440; metric cards still 58 px tall |

### Flip flag in the fixer's round-trip (16 / 20)

**It is a harness artefact, not a regression.** The fixer's script (`noise-r3-d.js` / `-f.js`) calls the native `flipBtn.click()` *after* choosing sheet or solid. The first verify only flipped when `topoMode==='half'`. `onFlipHalf()` has no topology guard, so the hidden button sets `halfInvert = true` in sheet or solid mode. The export then says `"mode":"shell"` or `"solid"` with `"half_invert":true`. Import keeps `half_invert` only for half-solid (`P.halfInvert = mode==='half' && g.half_invert===true`), so the round-trip gives `false`. That one key is the whole difference. Checked the same steps on all three builds:

| Step | `main` | `dc526ab` | `4ecbd45` |
|---|---|---|---|
| Sheet or solid, then hidden `flipBtn.click()` | export `half_invert:true` | `true`, round-trip → `false` | `true`, round-trip → `false` |
| Half-solid, tap flip (visible control) | `true` | `true`, round-trip equal | `true`, round-trip equal |
| … then tap Sheet | `false` (reset) | `false`, widget off | `false`, widget off |
| … then back to Half-solid | `false` | `false` | `false` |
| Flip control shown outside half-solid | no | no | no |

`onTopologyToggle` / `onFlipHalf` are the same code in all three. Only the glyph sync changed to `syncFlip`. A user cannot reach the flipped-outside-half state: the row is `display:none` and the widget follows `aria-checked`. Recipe round-trip with flip driven by real taps: **64 / 64** (below).

### Checklist

| Item | Result | Counts |
|---|---|---|
| Recipe round-trip | PASS | **64 / 64** random states, 10 types (6–7 each). Widgets drive every setting; topology and flip are real mouse taps. Modes: half + flip 10, half after flip on → off 8, half 10, sheet after flip-on-then-leave 9, solid after flip-on-then-leave 10, sheet 8, solid 9. 0 warnings; E_s / ν / grid restored 64 / 64; widgets match the natives after import 64 / 64 |
| Export identical to `main` | PASS | **10 / 10** (8 states incl. half + flip, mid-drag, homogenized 32³). Edit after a run: only the decided `homogenization` drop |
| Page errors | PASS | 0 in every run (4 widths, help, menu ×12, perf, shots, flip, round-trip) |
| Help "show" | PARTIAL | 24 cards, no duplicate buttons. Desktop: 25 land (13 default + 12 in a state that shows them) + 11 notes, 0 fails. Phone: 24 land + 11 notes, **1 fail: clip** (D5, still open: the sheet opens full over the clip radio, and the flash lands under it) |
| Targets ≥ 44 (effective hit area) | **FAIL** | See R1, R2 |
| Text < 11 px | PASS | 0 over 408 probes (4 widths × 5 types × 5 section states × top / bottom × peek / full, plus after a run and with the Recipe menu open) |
| Horizontal scroll 390 / 700 / 1024 / 1440 | PASS | 0 px over the same 408 probes |
| Compiles per drag | PASS | 0 on 4 sliders × 30 real pointer moves (frequency, seed, center, half-width), desktop + phone |
| Idle | PASS | 1 s idle: 0 draws, 0 glyph draws, 0 rAF (before and after the orbit / auto-rotate) |
| Frame callbacks double-scheduled | PASS | rAF wrapped to count a callback scheduled while the same one is still pending: **0** over 5 s orbit (214 / 290 rAF at 1440 / 390) and 5 s auto-rotate (104 / 219 rAF, 103 / 215 interactive draws, about one draw per rAF). Also 0 during the drags |
| `tests/gpu-parity.js` | PASS | file URL, low (96³): "PASS — the GPU preview bakes the same field the CPU exports" |
| Parity markers, SHADE / VIEW | PASS | 5 markers once each; SHADE + VIEW md5 `3a445ed8b8ca` in noise (branch + `main`), tpms, grain, beam, wave, foam. `DeterministicNoise` and `noiseGLSL` byte-identical to `main` |

### New defects

| # | Sev | Defect | Repro |
|---|---|---|---|
| R1 | M | **The sheet handle's 44 px hit area (`#sheetHandle::after{top:-22px}`) takes taps from the controls above the sheet.** Peek, 390 and 700: the clip X / Y / Z radios and the clip (i) drop to **31–32 px** tall effective (they were 41–42 at `a15d99b`). The bottom 13 px go to the handle, so a tap there moves the sheet. Full, 390: the View button's centre hits the handle. A tap on "View" collapses the sheet to peek and the menu does not open (`a15d99b`: the menu opened). At 700 full, View is 28 px tall effective (was 38). This is the "clip (i) ~43×30" the fixer noted | 390×844, peek: `elementFromPoint` 4 px above the bottom edge of the clip X radio → `#sheetHandle`. Set the sheet to full, tap View: the sheet drops to peek |
| R2 | L | (i) `z-index:3` with a 46 px box now covers neighbours. The grid dropdown is **35 px** tall effective (the grid (i) box covers its top 9 px) at all 4 widths. Clip X is 39 px wide (the clip (i) box covers its left 5 px). The distance (i) is 44×43 | Analyze, grid dropdown: `elementFromPoint` 20 px above its centre → `.f13h-i` |
| R3 | L (old) | Phone, sheet full: the view menu opens under the sheet, so its toggles are not reachable. Same at `a15d99b` and at 700 | 700×900, sheet full, View → `elementFromPoint` on the first toggle hits `.sec` |
| D5 | L (open) | Phone help "show" for clip: the flash lands under the full sheet | 390, help → clip → show |

D6–D10 from the first verify were not re-measured. The code paths they touch did not change.

### Screenshots (`docs/ui-audit/reverify-*.png`, read)

`reverify-{desktop,phone}-{field,volume,volume-half-flip,cell,analyze}.png` (fbm, analyze after a 32³ run), `reverify-phone-peek.png`, `reverify-{desktop,phone}-recipe-menu.png` (opened on first availability, fresh load), `reverify-{desktop,phone}-recipe-menu-settled.png`, `reverify-{desktop,phone}-help-note-octaves.png` (hidden-control note). In `reverify-phone-analyze.png` the run button is caught mid-animation: the accent pill fades over about 3 s. `a15d99b` does the same.

## Final verify (fffc119)

Branch `ui-refresh` at `fffc119` (kit liquid-ui 6c2c322, bundle header d9980c5), against `main` (`b9fdd74`, v0.12.0). 2026-11-25, headless Chrome (Playwright, swiftshader, DPR 1) on a shared machine that sat at 100 % CPU from other work during this run, so timing is for ratios only. No application code changed. Blocking rule (Matt): only things that break use block; targets near 44 px and cosmetic items are notes.

**Verdict: READY FOR MATT.** Every checklist item passes. R1, R2, R3 and D5 from the re-verify are fixed, and D1–D4 stay fixed. Nothing blocks. The notes below are near-44 targets and cosmetic items.

### Checklist

| # | Item | Result | Counts |
|---|---|---|---|
| 1 | Page errors | PASS | 0 page errors and 0 console errors at 390 / 430 / 700 / 1024 / 1440, in every run (audit, OVERLAP, export, round-trip, edge cases, help, menu ×12, perf, stress, timing, shots, Reduce Motion, no-WebGL) |
| 2 | Export = `main` | PASS | **10 / 10** (timestamp aside): 8 states (default; fbm o6; cellular manhattan half + flip; veined solid; curl sheet; warp seed 999; strut chebyshev; billow o8), 1 mid-drag (preview on screen, `_exact` false), 1 homogenized at 32³. Editing after a run: only the decided `homogenization` drop. A real tap on Recipe → Export JSON downloads `noise_veined_….json` at 390 and 1440 |
| 3 | Control map, no visible natives | PASS | 16 sliders, 3 dropdowns, segmented, flip toggle, run, clip radio, 5 view toggles, Recipe menu, rail, bar mounted. **0 visible native select / range / checkbox** over 72 type × section × width combinations |
| 4 | One section; rail / bar sync | PASS | Exactly one `.sec` in all 72 combinations. Real mouse clicks: rail Cell at 1024 → 700 bar shows Cell; bar Analyze at 700 → 1024 rail shows Analyze; 899 ↔ 900 keeps the section; ArrowUp on the rail moves it and the bar follows |
| 5 | Help (i) and "show" | PASS | (i) = **20** at every width, 24 cards with show, no duplicate buttons. Desktop: 25 land (in view, on top, drawer closed) + 11 notes ("This control shows for …"), 0 section flashes. Phone: 24 + 11. The 1 harness miss (octaves, fbm) is the row caught under the tab bar while the sheet rises: by 0.3–0.5 s it sits at 393–445 px, on top, still flashing (3 / 3 repeats). Clip "show" lands on phone (D5 fixed) |
| 6 | No horizontal scroll | PASS | 0 px (page, body, `#ctrlScroll`) over 72 audit combinations + 408 probes at 390 / 700 / 1024 / 1440 (peek and full) |
| 7 | Text ≥ 11 px | PASS | 0 under 11 px over the same probes, after a run (subscripts 11 px) and with the Recipe menu open |
| 8 | Targets ≥ 44 | PASS (notes) | Effective hit area (contiguous pixels that hit the element). All dropdowns, segmented, toggles, rail, bar, Recipe items (44 tall), E_s / ν, run, help close, show (62 × 44) and Undo (32 × 19 drawn, **44 × 44** effective) are ≥ 44. Near 44 (notes, not blockers): slider-head value 44–60 × 29 and slider (i) 44 × 26 (Matt's ~28 px decision); (i) beside a dropdown / segmented / clip 42 × 42; grid (i) 42 × 34 (stacked label) |
| 9 | OVERLAP (kit-wave4 check, verbatim) | PASS | Every section × 6 noise types × 3 topologies, top and scrolled to bottom, at **390 peek (73 probes), 390 full (144), 700 peek (73), 700 full (144), 1440 (145)**, plus the view menu open at 390 peek, 700 peek and 1440: **0 stolen taps by another control.** The only flags are a button losing area to its own rounded host: grid dropdown 94 % (all widths, known), Recipe button 96 % (390), distance dropdown 85 % at 390 peek when only 4 px of it shows above the peek edge. Full sheet: View's centre hits View; a tap collapses the sheet to peek and the menu opens with its first toggle on top (390, 700) |
| 10 | 0 compiles per drag; handler ≈ 0 | PASS | 6 sliders × 30 inputs: 0 links, handler median 0.2–0.3 ms (`main` 0.2). Real mouse drags (frequency, seed, isoLevel, thickness at 1440 and 390; frequency, isoLevel in timing): `drawStats.compile` +0. Noise-type change: 1 link the first time, 0 after |
| 11 | Timing vs `main`; idle; double frames | PASS | Table below. Idle 1 s: **0 draws, 0 glyph, 0 rAF** (before and after orbit / auto-rotate); `main` 47–61 rAF/s. **0 double-scheduled rAF callbacks** over the drags, a 5 s orbit (174 / 270 rAF at 1440 / 390) and 5 s of auto-rotate |
| 12 | Stall stress | PASS | 12 rounds each on frequency, isoLevel, seed (300–1500 ms stalls, releases outside the window): worst accent coverage **7.6 %** (rest 1–4 %), opaque share unchanged (10 %); dt 16.5–33.3 ms; 0 non-finite uniforms; widget = native after each. A "grab" class stuck once after a lost release and cleared on the next move (as before) |
| 13 | Field view | PASS | Rail, bar, segmented, sliders (detent notches), clip radio, dropdown, run, Recipe button and menu, at rest and mid-motion at 0.2×: smooth iso-lines, no seams or jumps (`final-*-fieldview-*.png`) |
| 14 | Reduce Motion | PASS | Squash and scale stay 1 (normal 0.82–1.22); slider bead 0.99–1.05 (D9, unchanged); drag, rail, segmented work |
| 15 | No WebGL | PASS | Native select / ranges / buttons visible and drive the export (cellular, 0.55, solid); fallback section tabs switch; header shows Queue / Mesh / Lab; status message shown; (i) 20. No help "show" buttons (the wire doesn't mount; logged at stage 10) |
| 16 | Recipe import | PASS | Round-trip **64 / 64** random states (10 types; widgets drive every setting, topology and flip by real mouse taps; half + flip 10, flip on → off 8, flip-then-leave sheet 9 / solid 10, plain 27), 0 warnings, E_s / ν / grid restored 64 / 64, widgets follow 64 / 64. Foreign tpms / grain / wave named and refused; untagged, array, no-meta refused; nothing changed on refusal. Rev-1 imports with its two warnings; rev 3 refused; newer major warns; unknown type refused; out-of-range / off-step clamped with 13 warnings; unknown keys ignored; bad JSON, `.txt`, non-recipe paste handled; file input, drop, paste and Undo restore exactly; paste inside E_s ignored. Real taps: Recipe → Open recipe… opens the chooser and imports (390 touch, 1440 / 1024 mouse), Undo by tap restores, Mesh opens `f13ld.mesh/?r=…` |
| 17 | Recipe menu stays open | PASS | 12 fresh loads (390 / 430 / 700 / 1440), tapped on first availability: open 5 s on 12 / 12, 1 with the queue item changing while open |
| 18 | `tests/gpu-parity.js` | PASS | 19 / 19 cases, file URL, quality low (96³): "PASS — the GPU preview bakes the same field the CPU exports" |
| 19 | Parity markers; SHADE / VIEW | PASS | 5 markers once each. SHADE + VIEW md5 `3a445ed8b8ca` (118 lines) in noise (branch + `main`), tpms, grain, beam, wave, foam, bundle. `DeterministicNoise` and `noiseGLSL` byte-identical to `main` |
| 20 | Header at 390 | PASS | 48 px, right edge 389 px |
| 21 | Screenshots read | PASS | 31 `final-*.png`, read |

### Earlier defects

| # | Status |
|---|---|
| D1 hidden-control "show" | Fixed (11 notes, 0 section flashes, desktop + phone) |
| D2 Recipe menu closing itself | Fixed (12 / 12; removing `#f13ldq-fallback` with the menu open keeps it open, desktop + phone) |
| D3 targets | Fixed within Matt's decision (see item 8) |
| D4 subscripts | Fixed (11 px) |
| D5 phone clip "show" | Fixed |
| R1 handle steals taps | Fixed (the handle is a 44 px box inside the sheet; OVERLAP 0 stolen; View works with the sheet full) |
| R2 (i) covers neighbours | Fixed (grid dropdown and clip X lose nothing to an (i)) |
| R3 view menu under the full sheet | Fixed (View collapses the sheet to peek; the menu is on top) |
| D6–D10 | Not re-measured (code unchanged); notes |

### Timing vs `main`

Canvas 1000 × 400, DPR 1, swiftshader, minimum over 3 rounds of medians. **The machine sat at 100 % CPU from other users' work**, so absolute numbers are 2–3× the re-verify's and single rounds swing widely.

| | `main` | `main@192` | new |
|---|---|---|---|
| Interactive frame | 40.5 ms (0.55×) | 21.7 | **16.7** / 26.3 / 46.4 ms at 0.4 / 0.6 / 0.85 |
| Rest frame, one pass | 90 ms (blocks) | 108.5 | 112.5 |
| Rest as shipped | 90 ms block | 108.5 block | **5 strips, longest 53.9 ms** (total 170) |
| Tier switch | 134 ms | 124 | 250 ms (rounds 250–659, noisy) |
| Idle 1 s | 0 draws, 47–57 rAF | 0 draws, 55–61 rAF | **0 draws, 0 glyph, 0 rAF** |
| Field tick → new field | 370–1076 ms | — | **25–111 ms** (preview bake) |

Interactive frames are about 2.4× cheaper than `main`, the longest blocking rest frame is about 1.7× shorter, and new fields show up about 10× sooner. The tier switch still costs more than `main` (D8: rest is 640 steps at 192³). The re-verify measured +23 % on a quiet machine; here the number is noisy. It is not a stall: the rest frame runs in strips.

### Notes (not blocking)

- Near-44 targets: slider-head value 29 px tall and (i) 26 px tall (Matt's decision); grid (i) 42 × 34.
- No WebGL: no help "show" buttons (the natives and (i) work).
- Analyze: the stiffness panel still reads "Zener A = …" while the metric card says "E max / E min". "Lime edges" label from the shared view block in a coral tool.
- Unchanged: D6 interactive speckle, D7 curl preview scale, D8 tier switch, D9 Reduce Motion tap pop (1.05), D10 1.4 s show flash.
- Rev-1 warning wording still for Matt (quoted above).

### Screenshots (`docs/ui-audit/final-*.png`, read)

`final-{desktop,phone}-{field,volume,volume-half-flip,cell,analyze}.png` (fbm; analyze after a 32³ run), `final-phone-peek.png`, `final-{desktop,phone}-recipe-menu-settled.png`, `final-{desktop,phone}-recipe-menu.png` (opened on first availability), `final-phone-viewmenu.png`, `final-{desktop,phone}-help.png`, `final-{desktop,phone}-help-note-octaves.png`, `final-{desktop,phone}-fieldview-{rest-volume,rest-recipe,mid-segmented,mid-slider,mid-sections}.png`, `final-desktop-reduce-motion.png`, `final-{desktop,phone}-nowebgl.png`.
