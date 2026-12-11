# Changelog

## v1.0.21 — 2026-12-11
- The 3D view now opens right inside the app: click the 3D view tab and the live model loads in place -- drag to orbit, right-drag to pan, scroll to zoom, double-click a duct to focus. Open in browser is still there as a button, and is used automatically if the built-in viewer can't start on a PC.

## v1.0.20 — 2026-12-11
- The 3D view is now interactive: click Open 3D view and the panel opens in your web browser, where you can drag to orbit, right-drag to pan, scroll to zoom, and double-click a duct to focus on it. Buttons toggle stick colors (matching the cut sheet) and run labels. It works offline and needs no extra software -- Blender is now optional and only used for photo-quality stills.

## v1.0.19 — 2026-12-11
- New 3D view tab: a photoreal render of the panel's wireway (real Panduit-style duct with slotted fingers, mounting slots and screws), built from the same plan as the cut sheet. Rendering uses Blender (free, blender.org); if Blender isn't installed, the tab explains how to get it and the rest of the app works as before. Renders take about 10 seconds per view with a graphics card.

## v1.0.18 — 2026-12-03
- Fewest sticks always wins. Every piece still keeps a factory edge, unless keeping one would mean buying an extra stick; then extra pieces are cut from mid-stick (no factory edge) between the two factory-end pieces. Ties are broken by fewer mid-stick pieces, then fewer scrap offcuts, then the smallest leftover. Example: three ~21 in 2-inch runs now come from 1 stick instead of 2.

## v1.0.17 — 2026-12-03
- Tested on the first real drawing with 1-inch wireway (measured 31.9 mm wide, single slot row). 1-inch ducts now draw with their measured 6.9 mm comb depth. Report wording: the 1-inch keep/scrap threshold is credited correctly, the hole line mentions the 1-inch single slot row, and single-stick cut sheets read '1 stick' instead of '1 sticks ... no two runs fit on one stick'. No change to any .scr output.

## v1.0.16 — 2026-12-03
- Detects 1-inch wireway (31.8 mm outer width, single slot row; holes on every other slot of that row, 200 mm keep/scrap threshold). 1-inch is unvalidated until a real 1-inch duct appears in a drawing. No change to 2/3/4-inch output.

## v1.0.15 — 2026-09-29
- Panel layout now marks each piece's factory edge in green too (left for horizontal ducts, top for vertical), matching the cut sheet, so you can tell which end to install first without cross-referencing.

## v1.0.14 — 2026-09-29
- Cut plan: fixed a case where the packer could leave one stick with an unnecessarily large gap between two paired pieces even though a same-cost, better-spread pairing existed.

## v1.0.13 — 2026-09-29
- Factory-edge preservation: finished pieces now come from the original ends of each stock stick, with a maximum of two pieces per stick and the remnant left in the center. Cut diagrams and mounting-hole placement follow the physical layout, including flipped right-end pieces.

## v1.0.12 — 2026-09-17
- Detailed panel and cut-plan PNGs now show the real slot pattern on untouched full-length sticks as well as optimized cut pieces.

## v1.0.11 — 2026-09-17
- Backplate/enclosure corner mounting holes near a duct's slots are no longer mistaken for a collision; a new test file's stray export geometry cleaned up.

## v1.0.10 — 2026-09-17
- Mounting holes now preserve every other original stock position through cuts and flips, without changing regenerated slot placement. Duplicate source ovals no longer produce extra holes.

## v1.0.9 — 2026-09-17
- Run schedule: Stock size column moved right.

## v1.0.8 — 2026-09-17
- Run schedule: no more empty strip on the right of the table.

## v1.0.7 — 2026-09-17
- Run schedule: fixed-width columns, headings aligned with their values, inches and mm in separate right-aligned columns.

## v1.0.6 — 2026-09-16
- Fixed misaligned columns in the Run schedule table.

## v1.0.5 — 2026-09-15
- Cut sheet and panel layout now use the same color for each stick, so a piece on the panel can be matched to its stick at a glance.

## v1.0.4 — 2026-09-15
- New name and logo: WirewayOpTi. Existing installs update automatically.

## v1.0.3 — 2026-09-15
- The app now updates itself: a newer release is downloaded and verified in the background and applied when you restart or close the app.

## v1.0.1 — 2026-09-15
- Larger, readable fonts on the cut-plan and panel-layout PNGs.

## v1.0.0 — 2026-09-14
- First release.
