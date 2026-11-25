---
name: adamantine-input-generator
description: Generate, review, and modify adamantine input files for additive-manufacturing thermal, mechanical, and coupled thermo-mechanical simulations. Use when creating a new adamantine input, modifying an existing one, or preparing an input for a Rescale job or a parameter sweep. Covers geometry/mesh, materials (solid/powder/liquid), heat sources and scan paths, boundary conditions, time stepping, discretization, and diagnostics.
---

# adamantine input generation

> BASELINE draft from the official docs/repo. Spots marked `LAB TODO` need ORNL judgment the
> public material does not carry.

## Scope

Create, review, or modify an adamantine input file for an additive-manufacturing simulation.
This skill produces the *input file only*; it does not run the simulation (Rescale handles
execution — see "Execution" below). Validation of the finished input is a separate step (see the
`adamantine-input-validator` skill); run that before submitting.

adamantine reads one input file (Boost property-tree **INFO** format, `.info`; a `.json`
extension is parsed as JSON). A scan-path file (referenced from the `sources` block) and, when a
mesh is imported, a mesh file are separate files the input references by name.

## Platform runtime rules (Rescale-supplied pointer — leave in place)

> Rescale fills in and maintains this pointer at integration time. Do **not** author sandbox,
> file-handling, upload, or job-submission mechanics in this skill — they live in a
> Rescale-owned runtime-conventions reference the agent reads at runtime. Keep this marker;
> keep the skill body physics-only. The line Rescale inserts reads roughly:
> *"Before acting, read the platform runtime-conventions reference — it defines the sandbox,
> the file-handoff contract, and the data rules you must follow."*

## Start from a golden deck — do NOT compose from memory

**This is the most important rule in this skill.** A deck composed from scratch can contain keys
or enum values that do not match the published adamantine version and only fail once the job
runs. Starting from a **version-matched golden reference deck** that is already known to run
avoids that.

So, before writing anything:

1. **Select the closest golden reference deck** from `../../grounding/golden-decks/`. Pick the
   one whose physics (thermal / mechanical / coupled), dimension (2D/3D), and heat-source type is
   nearest the request.
2. **Adapt that deck** to the requested parameters — change only what the request requires,
   preserve every construct the golden deck already gets right (section layout, key names, units,
   the `scan_path_file` reference, the run entrypoint).
3. **Only build from scratch as a last resort** — when no golden deck is close — and say so
   explicitly in your output, because this is the path most likely to emit a deck that fails at
   runtime.

Baseline golden decks in this bundle (`../../grounding/golden-decks/`):
- `thermal_2d_basic/` — 2D, single-material, thermal-only Goldak-laser case (built-in box mesh,
  adiabatic boundary). Template for simple 2D thermal requests.
- `thermal_3d_deposition/` — 3D thermal, Goldak laser, 316-steel, convective+radiative boundary,
  material deposition (the official "Thermal Simulation" example). Template for most 3D thermal
  work.
- `thermomechanical_3d/` — 3D coupled thermo-mechanical, with the `mechanical` physics, `clamped`
  boundary, and mechanical material properties a thermal deck lacks. Template for residual-stress
  / distortion requests.
- `electron_beam_2d_units/` — 2D thermal with an `electron_beam` source and a `units` block for
  non-SI (mm / mW) inputs. Template for electron-beam work and unit-overridden decks.
- `five_axis_3d/` — 3D thermal using the `event_series` scan-path format and a five-axis path.
  Template for event-series / multi-axis scan strategies (the `segment` and `event_series`
  formats are not interchangeable).
- LAB TODO: add version-matched decks for cases still not represented (imported mesh, data
  assimilation / ensemble — see `grounding/README.md` for the documented examples), and note the
  exact adamantine version each is matched to. Pick the closest deck to the request; a 2D thermal
  deck is not a template for a 3D mechanical run.

## Required inspection before generating

1. The golden decks (above) and which is closest to the request.
2. The adamantine version the golden deck is matched to (key names and enums are version-specific
   — e.g. `clamped` / `traction_free` boundaries and `units` blocks are 1.1+).
3. Files the input references — the **scan-path file** (always, for each beam) and a **mesh file**
   (only if `geometry.import_mesh` is true) — so they are provided as job inputs at run time.
4. Project conventions for units, output naming, and which quantities downstream analysis expects.

The golden deck — not the model's memory — is the source of truth for how a valid deck is built.
If a scientifically essential value is missing, ask — do not invent it.

> **Adaptation trap.** The `materials` block holds state-specific property tables (solid / powder
> / liquid) that are alloy-specific, and the `sources` block is tied to a specific scan path and
> beam type. Adapting a deck for a different alloy, beam, or scan strategy means changing those
> blocks deliberately, not editing one value and leaving the rest. LAB TODO: author a short
> per-case manifest of what must change when the alloy / beam / dimension differs from the golden
> deck.

## Determine the requested simulation

Pin these down before writing anything. If a scientifically essential value is missing, ask — do
not invent material properties, scan paths, beam power, or resolution.

- **Physics** — thermal, mechanical, or coupled thermo-mechanical (`physics.thermal`,
  `physics.mechanical`).
- **Geometry / mesh** — built-in box (`length`/`height`/`width` + `*_divisions`) or imported
  mesh (`import_mesh`, `mesh_file`, `mesh_format`); 2D or 3D (`geometry.dim`); powder layer and
  material deposition if the build adds material.
- **Materials** — number of materials; for each, the solid / powder / liquid states present and
  their properties (density, specific heat, thermal conductivity, and — for mechanical runs —
  the elastic/plastic parameters); phase-change data (`solidus`, `liquidus`, `latent_heat`);
  `property_format` (`polynomial` or `table`).
- **Heat source(s) & scan path** — number of beams; beam type (`goldak`, `electron_beam`,
  `gaussian`, `cube`); `max_power`, `depth`, `diameter`, `absorption_efficiency`; the scan-path
  file and its format (`segment` or `event_series`).
- **Boundary conditions** — thermal (`adiabatic`, `radiative`, `convective`) and, for mechanical
  runs, (`clamped`, `traction_free`); note that radiative/convective BCs require extra material
  properties (see validator).
- **Numerical configuration** — time-stepping method (`forward_euler`, `rk_third_order`,
  `rk_fourth_order`), `duration`, `time_step`; discretization `fe_degree` and `quadrature`;
  mesh `refinement`.
- **Diagnostics / outputs** — `post_processor.filename_prefix`, output interval; whether
  temperature-gradient / cooling-rate or microstructure export is needed.
- **Sweep / ensemble** — which parameters are meant to vary, and whether data assimilation /
  ensemble mode is used.

## Conventions

- **Units are SI** throughout (metres, seconds, kelvin, watts, kg/m³, J/kg·K, W/m·K) unless a
  top-level `units` block overrides a specific quantity (1.1+ allows mesh / heat-source power /
  velocity / scan-path units to be declared). State units on every physical value; do not bury
  constants inside a line without a comment.
- **Cross-checks the generated input must satisfy** (the validator enforces these in full; honour
  them while generating): domain bounds contain the scan path and any heat-source footprint;
  every state present defines density, specific heat, and thermal conductivity; species/fields a
  diagnostic references exist; boundary conditions match the enabled physics and carry the
  material properties they require.
- Read `references/parameter-checklist.md` for the full field list on a new case.

## Execution — target a Rescale job (NOT local HPC)

After generating/validating the input, the deployed skill hands off to a Rescale job via the
agent's platform tools:

- **Default — adapt a golden reference deck (see the top of this skill):** start from the
  version-matched golden deck and override only the fields the request changes; preserve the
  section layout and the scan-path reference.
- **Last resort — build from scratch:** only when no golden deck is close. Produce the full input
  here, flag that it was composed (not adapted), then the agent submits it. Expect a higher chance
  of runtime errors on this path.

Do NOT emit `mpirun`/`srun`/`sbatch` or local build commands. Rescale owns execution; the launch
mechanics live in `resourcing-notes.md` for the platform to consume.

## Validation (before handoff)

- Input parses as INFO/JSON and satisfies adamantine's own startup checks (see validator skill
  for the full enforced list).
- The scan-path file (and mesh file, if imported) are listed as job inputs.
- Entities are consistent: every state/material a source or boundary relies on is defined; every
  boundary condition's required material properties are present.
- Physical-consistency cross-checks pass (domain vs. scan path; time step vs. stability; mesh
  resolution vs. heat-source/melt-pool scale).
- Report any unverified scientific assumptions.

## Output behavior

- Report the generated configuration (physics, geometry, materials, source/scan path, boundary
  conditions, time stepping, diagnostics) concisely.
- Identify the external files the input references and any assumptions made.
- Do not launch anything; hand a validated input to the `adamantine-input-validator` skill, then
  to the agent for Rescale submission.
