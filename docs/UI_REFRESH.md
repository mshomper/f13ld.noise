# F13LD.noise — UI refresh log

| Stage | Date | Branch | Commit | Checks | Open decisions |
|---|---|---|---|---|---|
| 1. Audit | 2026-11-25 | `ui-refresh` | none yet | Screenshots 1440/1024/700/390; no horizontal scroll at any width; 0 JS errors (first-load WebGL context loss in headless swiftshader); 62 controls mapped; 0 compiles per slider drag | accent (coral vs cyan); frequency under Cell or Field; quality Low/Med/High fate; field-slider preview; clear stale homogenization; "Zener A" naming; extra help cards (i count); restore E_s/ν/grid on import; rev-1 recipes warn vs refuse. See `docs/UI_AUDIT.md` |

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
