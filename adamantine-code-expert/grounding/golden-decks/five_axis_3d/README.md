# Golden deck — five_axis_3d

A 3D thermal case using a **five-axis scan path in `event_series` format** — the reference for the
scan-path format the other decks don't use. A single Goldak source, convective+radiative
boundary, material deposition; the distinguishing feature is `scan_path_file_format event_series`
(vs. the `segment` format every other vendored deck uses).

## Files
- `five_axis.info` — the input deck.
- `five_axis_scan_path.txt` — the event-series five-axis scan path it references.

## Intended case layout
Shows a development-branch **`event_series`** input and a multi-axis scan path. The user supplies
the scan-path file. The two scan-path formats are not interchangeable; verify event-series options
against Adamantine 1.1 before writing a reference to the user's file.

## Provenance
- Source: adamantine repository `tests/data/five_axis.info` (+ scan path).
- Repo: https://github.com/adamantine-sim/adamantine
- Vendored from branch `master`, commit `c6d64a7b6447d17915532b3254cd87988fbf16ba` (2026-11-06).
- License: Apache-2.0 WITH LLVM-exception.

## Version compatibility (not certified against target build)
From development `master` (post-1.1). Verify event-series support and every other key against the
Adamantine 1.1 release schema before reuse. The example path data is not an input to copy.
