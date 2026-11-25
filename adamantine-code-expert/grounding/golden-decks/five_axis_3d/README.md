# Golden deck — five_axis_3d

A 3D thermal case using a **five-axis scan path in `event_series` format** — the reference for the
scan-path format the other decks don't use. A single Goldak source, convective+radiative
boundary, material deposition; the distinguishing feature is `scan_path_file_format event_series`
(vs. the `segment` format every other vendored deck uses).

## Files
- `five_axis.info` — the input deck.
- `five_axis_scan_path.txt` — the event-series five-axis scan path it references.

## What it is the template for
Requests that need the **`event_series`** scan-path format, or **multi-axis / non-planar scan
strategies**. The two scan-path formats are not interchangeable, so an event-series request should
start here rather than from a `segment`-format deck.

## Provenance
- Source: adamantine repository `tests/data/five_axis.info` (+ scan path).
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception.

## Version caveat (LAB TODO)
From `master` (post-1.1). ORNL must confirm the deployed version and re-verify this deck against
it. See `../../README.md`.
