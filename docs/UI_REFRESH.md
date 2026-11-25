# F13LD.noise — UI refresh log

| Stage | Date | Branch | Commit | Checks | Open decisions |
|---|---|---|---|---|---|
| 1. Audit | 2026-11-25 | `ui-refresh` | none yet | Screenshots 1440/1024/700/390; no horizontal scroll at any width; 0 JS errors (first-load WebGL context loss in headless swiftshader); 62 controls mapped; 0 compiles per slider drag | accent (coral vs cyan); frequency under Cell or Field; quality Low/Med/High fate; field-slider preview; clear stale homogenization; "Zener A" naming; extra help cards (i count); restore E_s/ν/grid on import; rev-1 recipes warn vs refuse. See `docs/UI_AUDIT.md` |
| 2. Layout shell | 2026-11-25 | `ui-refresh` | see `git log` (stage 2 commit) | 0 page errors desktop + phone; no horizontal scroll at 1440/1024/700/390 (page and control column); 0 targets under 44 px (hit boxes counted); text under 11 px: 0 real (3 hits are glyph buttons set to `font-size:0` and drawn as icons); export JSON byte-identical to `main` on 7 of 7 states, the 8th (homogenize, then edit) differs only by the cleared `homogenization` block as decided; help (i) 16 -> 21 (+5 cards: seed, cell jitter, vein turbulence, vein frequency, flip side); 25 show buttons, 50 of 50 land on their control (desktop + phone), hidden rows show a message; `tests/gpu-parity.js` PASS (run against the file URL) | Quality control still present (stage 4); sliders, selects and the view menu are still native until stage 3; desktop rail and phone tab bar are fallback buttons until the widget stage; `◐ view` glyph, help close `×` and `Tutorial ↗` come from shared blocks and are hidden or replaced by CSS only (`Tutorial ↗` arrow remains); first-load WebGL context loss in headless swiftshader unchanged |
| 3. Widgets | 2026-11-25 | `ui-refresh` | `7f82f99` | Kit `f13ld-wave1-kit` c558bea inlined. Mounted: 16 sliders, 3 dropdowns (noise type grouped Smooth / Cellular, distance, grid), 1 segmented (topology), 1 toggle (flip), 1 progress button (run), 1 clip radio, 5 view-menu toggles, rail + tab bar. 0 page errors desktop + phone; no horizontal scroll at 390/700/1024/1440 (64 type x section x width combos); 0 visible native selects/checkboxes/ranges; 0 targets under 44 px; export JSON byte-identical to stage 2 and to `main` on 7 of 7 states driven through widgets (incl. homogenize at 32); 64 widget-to-app / app-to-widget checks pass (all 16 sliders, 3 selects, segmented, flip, clip, view toggles + reset, rail/bar, run); stall stress (isoLevel, frequency; 300-1500 ms stalls, releases outside the window): worst accent fill 8% of canvas, dt bounded 16-33 ms; Reduce Motion: works, scale/squash stay 1; no WebGL: native controls usable, section fallback tabs work; help (i) 21; 25 show buttons, 14 land on their control, 11 hidden-by-type rows show the message; `tests/gpu-parity.js` PASS (file URL); SHADE/VIEW blocks identical (modulo CRLF), parity markers present | Quality control untouched (stage 4). Export / Mesh / Lab / Queue stay as buttons until the Recipe menu (stage 5); the template's header rules for it are left out of `#f13ui-style`. `◐ view` and help `×` are inside shared blocks and stay CSS-covered; `Tutorial ↗` arrow replaced at runtime by a drawn icon. Kit: slider value button hit box is under 44 px wide for one-character values (tool CSS widens it). Noise-type options moved into `<optgroup>`s (value order unchanged). E_s / ν stay native |

## Decisions (Matt, 2026-11-25)

Shared, all wave 1 tools:
- **Quality:** automatic, as in TPMS. Remove the manual quality control (buttons or slider); its help (i) goes with it.
- **Stale analysis:** clear homogenization / stiffness results when the design changes, and on import. Exports carry results only for the current design.
- **Missing help cards:** add them; the (i) count rises by that number (record the new count).
- **Field sliders that re-bake:** show a low-res preview bake while dragging, full bake on release. Keep it only if it measures faster to first change than today and does not slow the full bake.
- **Accent:** derived from the tool colour in the F13LD brand guidelines v2.0 (hue kept, lifted to L 0.80 for the dark UI). Final value pending Matt.

This tool:
- **Accent (proposed):** coral `oklch(0.80 0.115 39)` ≈ `#fea386`, from brand stroke `#712B13`.
- **Bake resolution:** fixed 192³ (today's High). Preview bake 96³ while a field slider moves. Keep `currentQuality` / `onQualityChange` working for `tests/gpu-parity.js` and the Sweep harness (CLAUDE.md).

- Frequency under Field. Rename "Zener A" card to "E max / E min". Import restores E_s / ν / grid (inputs). Revision-1 recipes import with a warning.

Stage 1 approved by Matt 2026-11-25 ("use your picks").
