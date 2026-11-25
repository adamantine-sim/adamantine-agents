# Golden deck — thermal_2d_basic

A known-good, minimal **2D, single-material, thermal-only** adamantine case: built-in box mesh,
one Goldak (laser) heat source along a 2-segment scan path, adiabatic boundary, `forward_euler`
time stepping, degree-3 thermal elements.

## Files
- `input.info` — the input deck.
- `input_scan_path.txt` — the segment-format scan path the deck references.

## What it is the template for
Simple 2D thermal requests (single material, one laser source, built-in box mesh). The
input-generator adapts this deck first for that class. It is **not** a template for 3D,
mechanical / coupled, electron-beam, imported-mesh, or powder-deposition cases — see
`../../README.md` for the golden decks ORNL still needs to add for those.

## Provenance
- Source: adamantine repository `applications/input.info` and `applications/input_scan_path.txt`.
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception (adamantine's license).

## Version caveat (LAB TODO)
This deck is from the repo's `master`, which is **post-1.1 / pre-next-release**. adamantine's
input keys and enum values are version-specific (e.g. `clamped`/`traction_free` boundaries,
`units` blocks, and `scan_path_for_duration` are 1.1+; `mechanical_time_step_factor` is 1.2+).
ORNL must confirm the exact adamantine version it deploys on Rescale and re-verify this deck
against it — or replace it with a deck matched to that version. A deck valid for one version can
be invalid for another.
