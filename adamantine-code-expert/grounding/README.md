# Grounding corpus — adamantine

Authoritative source material the agent reasons from, so it cites adamantine's own documentation
and known-good decks rather than general web knowledge.

> **Status: seeded from official, public sources.** Five golden decks are vendored (see
> `golden-decks/`), covering the main case classes and input constructs. Rounding out the corpus
> — decks for cases ORNL cares about that aren't represented, and any internal manuals/alloy data
> — is a LAB TODO.

## What's here now

Vendored golden decks (each with a `README.md` giving provenance and the version caveat). They're
curated to cover distinct case classes and input constructs, not every test fixture in the repo:

- **`golden-decks/thermal_2d_basic/`** — a minimal 2D, single-material, thermal-only Goldak case
  (`applications/input.info`). The template for simple 2D thermal requests.
- **`golden-decks/thermal_3d_deposition/`** — the official "Thermal Simulation" example:
  3D, Goldak laser, 316-steel, convective+radiative boundary, material deposition
  (`tests/data/demo_316_short.info`). The template for most 3D thermal work.
- **`golden-decks/thermomechanical_3d/`** — a 3D coupled thermo-mechanical case
  (`tests/data/thermoelastic_bare_plate.info`): mechanical physics, `clamped` boundary,
  mechanical material properties. The template for residual-stress / distortion requests.
- **`golden-decks/electron_beam_2d_units/`** — a 2D thermal case with an **electron-beam** source
  and a **`units` block** for non-SI inputs (`tests/data/integration_2d_units.info`). The
  template for electron-beam work and for decks specified in mm / mW units.
- **`golden-decks/five_axis_3d/`** — a 3D thermal case using the **`event_series`** scan-path
  format and a five-axis path (`tests/data/five_axis.info`). The template for event-series /
  multi-axis scan strategies.

## Authoritative sources (reference, not vendored)

- **Official documentation:** https://adamantine-sim.github.io/adamantine/ — governing equations,
  algorithmic choices, data assimilation, input-file reference, scan-path and material-deposition
  formats, run/visualization, and examples.
- **Source repository:** https://github.com/adamantine-sim/adamantine — the input schema is
  defined by `source/validate_input_database.cc` and the `// PropertyTreeInput` comments in
  `source/`; the canonical example deck is `applications/input.info`; release history is in
  `CHANGELOG.md`.
- **Tutorials:** https://github.com/adamantine-sim/adamantine-tutorials
- **More documented example decks in `tests/data/`** (not vendored — good candidates for ORNL to
  add as golden decks): data assimilation / ensemble (`bare_plate_L_da.info`,
  `bare_plate_L_ensemble.info`, `bare_plate_L_da_augmented.info`, with the `bare_plate_L_*`
  scan path, CSV point-cloud data, and log), AMR and anisotropic thermal variants
  (`demo_316_short_amr.info`, `demo_316_short_anisotropic.info`), five-axis scan
  (`five_axis.info`), units (`integration_2d_units.info`), and material-property table vs.
  polynomial forms (`material_property_table.info`, `material_property_polynomial.info`). All on
  `master`.

## What to add (LAB TODO — ORNL)

- **Golden decks for cases not yet represented.** The five vendored decks cover 2D thermal,
  3D thermal + deposition, 3D thermo-mechanical, electron-beam + units, and event-series five-axis.
  Still worth adding, version-matched: imported mesh (e.g. `HourGlass_AOP.info`, which needs its
  mesh file), data assimilation / ensemble (the `bare_plate_L_*` examples above, which need their
  experimental CSV + log), and any ORNL-specific build. Name each deck, note the exact adamantine
  version it is matched to, and say which request class it is the template for.
- **Vetted alloy property sets** (316L, Ti-6Al-4V, Inconel, …) in `polynomial` or `table` form —
  these are not in the public docs.
- **Any internal manuals, process notes, or key papers** describing the methods and their valid
  regimes.

## Format

- Prefer plain text / Markdown (most searchable). Input decks stay in their native `.info` /
  `.txt`. PDFs are fine; Rescale extracts text at ingestion.
- Name files descriptively; group a golden deck's files in one directory with a `README.md` noting
  its version and what it is the template for.
- Keep it curated and authoritative — this corpus is what the agent trusts first.
