# Grounding corpus — adamantine

Authoritative source material the agent uses, prioritized over general domain knowledge.

> **Status: seeded from official, public sources.** Five example decks are vendored (see
> `golden-decks/`), covering common case classes and input constructs. They came from development
> `master`, so they are layout references, not certified templates for Adamantine 1.1.

## What's here now

Vendored development-branch decks (each with a provenance note). Use them only as layout references;
compare against the 1.1 release schema before reuse:

- **`golden-decks/thermal_2d_basic/`** — a minimal 2D, single-material, thermal-only Goldak case
  (`applications/input.info`). A layout example for 2D thermal requests; check its keys against 1.1.
- **`golden-decks/thermal_3d_deposition/`** — the official "Thermal Simulation" example:
  3D, Goldak laser, 316-steel, convective+radiative boundary, material deposition
  (`tests/data/demo_316_short.info`). A layout example; use the release/1.1 version for schema.
- **`golden-decks/thermomechanical_3d/`** — a 3D coupled thermo-mechanical case
  (`tests/data/thermoelastic_bare_plate.info`): mechanical physics, `clamped` boundary,
  mechanical material properties. A layout example; use the release/1.1 version for schema.
- **`golden-decks/electron_beam_2d_units/`** — a 2D thermal case with an **electron-beam** source
  and a **`units` block** for non-SI inputs (`tests/data/integration_2d_units.info`). The
  layout example; use the release/1.1 version for electron-beam and non-SI inputs.
- **`golden-decks/five_axis_3d/`** — a 3D thermal case using the **`event_series`** scan-path
  format and a five-axis path (`tests/data/five_axis.info`). Development snapshot only; do not
  treat it as a 1.1 template without a 1.1-validated event-series reference.

## Authoritative sources (reference, not vendored)

- **Official documentation:** https://adamantine-sim.github.io/adamantine/ — governing equations,
  algorithmic choices, data assimilation, input-file reference, scan-path and material-deposition
  formats, run/visualization, and examples.
- **Source repository:** https://github.com/adamantine-sim/adamantine — use
  `release/1.1/source/validate_input_database.cc` and the `// PropertyTreeInput` comments in the
  1.1 source for the target schema. `applications/input.info` on development `master` is not a
  1.1 reference; release history is in `CHANGELOG.md`.
- **Tutorials:** https://github.com/adamantine-sim/adamantine-tutorials
- **Adamantine 1.1 release examples:** use the `release/1.1` branch under `tests/data/` for
  version-matched references, including `demo_316_short.info`, `thermoelastic_bare_plate.info`,
  `integration_2d.info`, and `integration_2d_units.info`.
- **MIST material records:** https://github.com/ORNL-MDF/mist — the preferred source for material
  property values, with units and source metadata. See `../skills/adamantine-input-generator/references/materials-from-mist.md`.
- **More documented example decks in `tests/data/`** (not vendored): data assimilation / ensemble
  (`bare_plate_L_da.info`, `bare_plate_L_ensemble.info`, `bare_plate_L_da_augmented.info`, with
  companion experimental data), AMR and anisotropic thermal variants
  (`demo_316_short_amr.info`, `demo_316_short_anisotropic.info`), five-axis scan (`five_axis.info`),
  and material-property table vs. polynomial forms (`material_property_table.info`,
  `material_property_polynomial.info`). Check the `release/1.1` ref before using any example;
  development `master` versions are not 1.1 references.

## Optional project references

- **Additional version-matched examples.** The bundle's examples cover 2D thermal,
  3D thermal + deposition, 3D thermo-mechanical, electron-beam + units, and development-snapshot
  event-series five-axis. Imported mesh (`HourGlass_AOP.info`, which needs its mesh file), data
  assimilation / ensemble, and project-specific builds need a matching 1.1 reference before use.
  Each added deck should state the exact Adamantine version and intended request class.
- **Additional MIST records** for the requested alloy and state properties not covered by available
  examples; the agent asks if MIST does not provide a required field.
- **Internal manuals, process notes, or key papers** describing methods and their valid regimes.

## Format

- Prefer plain text / Markdown (most searchable). Input decks stay in their native `.info` /
  `.txt`. PDFs are fine; Rescale extracts text at ingestion.
- Name files descriptively; group an example deck's files in one directory with a `README.md`
  noting its version and intended use.
- Keep it curated and authoritative — this corpus is what the agent trusts first.
