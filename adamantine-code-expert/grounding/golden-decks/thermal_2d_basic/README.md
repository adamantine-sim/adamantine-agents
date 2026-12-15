# Golden deck — thermal_2d_basic

A known-good, minimal **2D, single-material, thermal-only** adamantine case: built-in box mesh,
one Goldak (laser) heat source along a 2-segment scan path, adiabatic boundary, `forward_euler`
time stepping, degree-3 thermal elements.

## Files
- `input.info` — the input deck.
- `input_scan_path.txt` — the segment-format scan path the deck references.

## Intended case layout
Shows the structure of a simple 2D thermal request (single material, one laser source, built-in box
mesh). It is a development-branch layout example, not a validated Adamantine 1.1 input.

## Provenance
- Source: adamantine repository `applications/input.info` and `applications/input_scan_path.txt`.
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception (adamantine's license).

## Version compatibility (not certified against target build)
This deck is from the repo's `master`, which is **post-1.1 / pre-next-release**. adamantine's
input keys and enum values are version-specific (e.g. `clamped`/`traction_free` boundaries,
`units` blocks, and `scan_path_for_duration` are 1.1+; `mechanical_time_step_factor` is 1.2+).
The agent targets Adamantine 1.1. Verify every key and enum against the 1.1 release before reuse.
