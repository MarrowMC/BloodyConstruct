# BloodyConstruct Agent Guide

Domain architecture and invariants live in [internal/ARCHITECTURE.md](internal/ARCHITECTURE.md). This file records only non-discoverable operational contracts.

## Build, Test, and Live Verification

- **Never run `blood` directly in repo root**: dependencies require the staged workspace.
- **Fast static + strict-wiring + atlas check (~1.2s incremental)**:
  `VESSEL=0 BLOOD_CHECK=1 bash internal/work/pack.sh check`
- **Single-test inner loop (~10s warm, use while iterating before running the full suite)**:
  `BLOOD_THREADS=6 bash internal/work/headless.sh -k '<test-name-substring>'`
- **Fast local pre-commit gate (~12s warm / ~30s edited: strict-wiring + atlas parity + Blood UI invariants)**:
  `bash internal/work/gate.sh`
- **Full headless suite (~2m)**:
  `bash internal/work/headless.sh`
- **Fuse pack for live MC 26.4.1**:
  `bash internal/work/pack.sh fuse`
- **Fast GUI visual capture (~30s, auto-emits `zoom_audit.png`)**:
  `bash internal/work/live.sh <run-name> tests/e2e/gui_showcase_720p.json`
- **Full E2E persistence suite (381 checks, run before final handoff)**:
  `bash internal/work/live.sh <run-name> tests/e2e/01_smeltery_tools_persistence_720p.json`

## Hard Repo Contracts

- **Single namespace**: every `.blood` file under `src/` declares `namespace tinkersconstruct`; never create child `package.blood` or `marrow.blood` manifests under `src/`.
- **Zero em dashes (`U+2014`) in `.blood` files**: strict-wiring rejects them.
- **16x16 palette-swapping pipeline (pure Blood CLI)**: run `bash internal/work/bc-tools.sh palette --validate-only` after any texture/atlas edit (also wired into `check.sh`, ~26ms). Never ship procedural HD upscales or duplicate vanilla Iron/Copper/Gold ingots.
- **E2E hardcoded GUI click coordinates (`640x360`, `gx=232, gy=92`)** in `tests/e2e/01_smeltery_tools_persistence_720p.json` (also pinned in `src/ui/gui_overhaul_tests.blood`):
  - Hotbar: `y=253`, Smeltery melt slots 0/1: `(249,120)` / `(269,120)`, Smeltery tank: `(348,134)`.
  - Tinker Station Repair slot 0 (tool): `(277,151)`, slot 1 (modifier): `(255,137)`, connected tab 2: `(305,80)`.
  - Guidebook Alloys tab: `(374,86)`.
- **Console commands in `mc-driver` scenarios**: console sender has `pid == 0`, so player commands MUST use `/execute as @p run tconstruct give <tool|part> <mat[,mat,...]>` and `/execute as @p run tconstruct modifiers add <id> <lvl>`.

## Marrow `Ui` Engine Gotchas

- **Output slots**: always use `g_draw_output_slot` (pairs `SPR_SLOT_LARGE` with `SLOT_FLAG_OUTPUT | SLOT_FLAG_NO_FRAME`) to avoid double-inset boxes.
- **Dark text fields**: `Ui.text_edit` draws its built-in placeholder in `#707070`, which vanishes on dark wells. Pass `""` with `EDIT_FLAG_BORDERLESS` and render a `0xA4AA_B4FF` placeholder directly when empty and unfocused.
- **Light-panel disabled buttons**: use `g_stone_btn` or `g_scroll_chevron`, never `theme.SPR_BTN_DISABLED` (pitch black) on `#C6C6C6` panels or active book tabs.
- **Client-side part previews**: use `intern_part_preview_client` (`Ui.component_intern_client`, cached per item/meta) to render real material parts without `WorldWrite`.
- **Visual QA rule**: always inspect `.marrow/live/<run>/zoom_audit.png` (2x-3x nearest-neighbor crops) before presenting GUI changes.
