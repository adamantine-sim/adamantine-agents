# Golden deck — thermomechanical_3d

A **3D coupled thermo-mechanical** case (`physics.thermal true` + `physics.mechanical true`): the
thermoelastic bare-plate deck. A built-in 3D box, a single Goldak source along a segment scan
path, single material with solid/powder/liquid states plus the mechanical properties
(`thermal_expansion_coef`, Lamé / elastic parameters), `adiabatic` thermal boundary and an
`adiabatic,clamped` boundary (mechanical runs require at least one clamped boundary), and separate
`thermal` and `mechanical` discretization blocks.

## Files
- `thermoelastic_bare_plate.info` — the input deck.
- `thermoelastic_bare_plate_scan_path.txt` — the segment scan path it references.

## What it is the template for
Coupled thermo-mechanical requests (residual stress / distortion). It is the reference for how
the `mechanical` physics, the `clamped` boundary, the mechanical material properties, and the
`discretization.mechanical` block fit together — the parts a thermal-only deck does not have.

## Provenance
- Source: adamantine repository `tests/data/thermoelastic_bare_plate.info` (+ scan path).
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception.

## Version caveat (LAB TODO)
From `master` (post-1.1). The `clamped` / `traction_free` mechanical boundaries are 1.1+ and the
mechanical path is newer than the thermal one — ORNL must confirm the deployed version supports
coupled runs as configured here and re-verify this deck against it. See `../../README.md`.
