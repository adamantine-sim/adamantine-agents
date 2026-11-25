# Golden deck — thermal_3d_deposition

The **3D thermal** case from adamantine's official "Thermal Simulation" example: a 10×2×10 mm box
(built-in mesh), a single Goldak (laser) source at 400 W along a segment scan path, single
316-type steel material with solid/powder/liquid states, `convective,radiative` boundary to a
300 K environment, and **material deposition** enabled (new material added ahead of the moving
beam).

## Files
- `demo_316_short.info` — the input deck.
- `demo_316_short_scan_path.txt` — the segment scan path it references.

## What it is the template for
3D thermal requests with a laser source and material deposition (powder-bed / DED-style builds).
Adapt this for most 3D thermal work. Its documented variants (not vendored) are good next steps:
`demo_316_short_amr.info` adds adaptive mesh refinement; `demo_316_short_anisotropic.info`
switches to adiabatic boundaries and anisotropic conductivity — both in `tests/data/`.

## Provenance
- Source: adamantine repository `tests/data/demo_316_short.info` (+ scan path), the input file
  used by the official "Thermal Simulation" example
  (https://adamantine-sim.github.io/adamantine/doc/examples/thermal_simulation.html).
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception.

## Version caveat (LAB TODO)
From `master` (post-1.1). adamantine input keys/enums are version-specific; ORNL must confirm the
deployed version and re-verify this deck against it. See `../../README.md`.
