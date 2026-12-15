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

## Intended case layout
Shows a coupled thermo-mechanical layout (residual stress / distortion), including how
the `mechanical` physics, the `clamped` boundary, the mechanical material properties, and the
`discretization.mechanical` block fit together — the parts a thermal-only deck does not have.

## Provenance
- Source: adamantine repository `tests/data/thermoelastic_bare_plate.info` (+ scan path).
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception.

## Version compatibility (not certified against target build)
From development `master` (post-1.1). Verify the mechanical boundary options and every other key
against the Adamantine 1.1 release schema before reuse.
