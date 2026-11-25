# Golden deck — electron_beam_2d_units

A 2D thermal case driven by an **electron-beam** source, and the reference for the **`units`
block** (declaring non-SI input units). The deck opens with a `units` section setting mesh,
scan-path, dimension, power (`milliwatt`), and velocity to millimetre-based units, so the numeric
values in the rest of the deck are read in those units rather than SI.

## Files
- `integration_2d_units.info` — the input deck.
- `scan_path_units.txt` — the segment scan path it references.

## What it is the template for
Two things the laser/SI decks don't show:
- **`type electron_beam`** heat sources (vs. `goldak`).
- **Non-SI inputs via the `units` block** — when an engineer wants to specify a deck in mm / mW /
  mm·s⁻¹ instead of metres / watts / m·s⁻¹. Adapt this deck's `units` block rather than
  hand-converting values.

## Provenance
- Source: adamantine repository `tests/data/integration_2d_units.info` (+ scan path).
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception.

## Version caveat (LAB TODO)
From `master` (post-1.1). The `units` block is a 1.1+ feature. ORNL must confirm the deployed
version supports it and re-verify this deck against it. See `../../README.md`.
