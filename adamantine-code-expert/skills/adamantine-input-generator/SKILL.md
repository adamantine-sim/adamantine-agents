---
name: adamantine-input-generator
description: Generate, review, and modify Adamantine 1.1 JSON input files for thermal, mechanical, and coupled thermo-mechanical simulations. Use when creating or revising an input file. Covers geometry/mesh, MIST materials, heat-source settings, user-supplied scan-path references, boundary conditions, time stepping, discretization, and diagnostics.
---

# adamantine input generation

Target Adamantine 1.1. Use the 1.1 release schema and examples. Treat development-branch decks
in this bundle as layout references only unless each key and enum is checked against 1.1.

## Scope

Create, review, or modify an Adamantine 1.1 input file. Use JSON by default so the Python validator
can read it; use INFO only when the user requests it. The user supplies the scan-path file; preserve
its filename and supplied format. Never create or modify scan-path data. This skill does not run or
submit simulations.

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

## Ground every input in Adamantine 1.1 — do NOT compose from memory

**This is the most important rule in this skill.** A deck composed from memory can contain keys
or enum values that do not match Adamantine 1.1. Prefer a release example that matches the case;
when none fits, build from the 1.1 schema and clearly report the validation limits.

So, before writing anything:

1. **Select the closest Adamantine 1.1 release example** when one matches the requested physics,
   dimension, and heat-source type; otherwise use the 1.1 schema and version-matched documentation.
2. **Adapt or construct the deck** using only documented 1.1 keys and enums. Preserve working
   structure when adapting an example, and reference the exact user-supplied scan-path filename and
   format.
3. If no matching example exists, continue from the schema when the required facts are known. State
   that the configuration lacks a matching example; ask only for missing scientific inputs needed
   to author the requested case.

The local example decks in this bundle were copied from Adamantine development `master`, not the
1.1 release. Treat them as layout references only; verify every key and enum against the 1.1
schema before reuse. The 1.1 release includes `demo_316_short.info`,
`thermoelastic_bare_plate.info`, `integration_2d.info`, and `integration_2d_units.info` under
[`tests/data/`](https://github.com/adamantine-sim/adamantine/tree/release/1.1/tests/data). No
version-matched five-axis golden deck is included here; do not treat the development example as a
1.1 template without checking its constructs against the 1.1 schema.

Development-branch reference decks in this bundle:
- `thermal_2d_basic/` — development-snapshot 2D thermal layout example (built-in box mesh,
  adiabatic boundary); not a 1.1-validated template.
- `thermal_3d_deposition/` — 3D thermal, Goldak laser, 316-steel, convective+radiative boundary,
  material deposition (the official "Thermal Simulation" example); use its `release/1.1` version
  for 1.1 cases.
- `thermomechanical_3d/` — 3D coupled thermo-mechanical, with the `mechanical` physics, `clamped`
  boundary, and mechanical material properties a thermal deck lacks; use its `release/1.1` version
  for 1.1 cases.
- `electron_beam_2d_units/` — 2D thermal with an `electron_beam` source and a `units` block for
  non-SI (mm / mW) inputs; use its `release/1.1` version for 1.1 cases.
- `five_axis_3d/` — development-snapshot example of the `event_series` format. Check that the
  requested path format and all related input options are supported by 1.1; `segment` and
  `event_series` are not interchangeable.
- Cases without a matching versioned example (including imported meshes and advanced modes) can be
  built from the 1.1 schema when their required inputs are known. Ask only when a key's meaning,
  required scientific value, or file convention cannot be established. The existing examples in
  `grounding/README.md` are leads, not validated templates for another version.

## Required inspection before generating

1. The closest 1.1 release reference, when available. Never assume a development-branch deck is
   valid for 1.1 without checking it against the release schema.
2. The scan-path file supplied by the user, including its filename and format. Confirm it is
   available and reference it exactly; never create or edit it.
3. The user's mesh file and format when `geometry.import_mesh` is true.
4. Project conventions for units, output naming, and quantities downstream analysis expects.

The golden deck — not the model's memory — is the source of truth for how a valid deck is built.
If a scientifically essential value is missing, ask — do not invent it.

> **Adaptation trap.** The `materials` block holds state-specific property tables (solid / powder
> / liquid) that are alloy-specific, and the `sources` block is tied to a specific scan path and
> beam type. Adapting a deck for a different alloy, beam, or scan strategy means changing those
> blocks deliberately, not editing one value and leaving the rest. Use this adaptation checklist:
> per-case manifest when a deck is adapted: recheck physics flags, dimension, geometry/mesh mode,
> material count and every state property, phase-change values, beam type and parameters, supplied
> scan-path reference, boundary conditions and required properties, unit declarations, time step,
> discretization, refinement, outputs, and diagnostics. Treat any value not specified by the user
> or an approved source as unresolved instead of inheriting it from the example.

## Determine the requested simulation

Pin these down before writing anything. If a scientifically essential value is missing, ask — do
not invent material properties, scan paths, beam power, or resolution.

- **Physics** — thermal, mechanical, or coupled thermo-mechanical (`physics.thermal`,
  `physics.mechanical`).
- **Geometry / mesh** — built-in box (`length`/`height`/`width` + `*_divisions`) or imported
  mesh (`import_mesh`, `mesh_file`, `mesh_format`); 2D or 3D (`geometry.dim`); powder layer and
  material deposition if the build adds material.
- **Materials** — load the user's chosen material with the MIST library (`mistlib`; see
  `references/materials-from-mist.md`), not by reading its JSON by hand. Map only the properties
  it actually provides; retain MIST field names, units, source citations, temperature range, and
  uncertainty in the summary. For each Adamantine state, require values for density, specific heat,
  thermal conductivity, and mechanical properties when applicable. MIST omissions (commonly powder
  and plastic/mechanical parameters) remain unresolved; ask rather than copy across states.
  Then determine the number of materials; for each, the solid / powder / liquid states present and
  their properties (density, specific heat, thermal conductivity, and — for mechanical runs —
  the elastic/plastic parameters); phase-change data (`solidus`, `liquidus`, `latent_heat`);
  `property_format` (`polynomial` or `table`).
- **Heat source(s)** — number of beams; beam type (`goldak`, `electron_beam`, `gaussian`, `cube`);
  `max_power`, `depth`, `diameter`, `absorption_efficiency`. Use the filename and format
  (`segment` or `event_series`) from the user's scan-path file; do not author path data.
- **Boundary conditions** — thermal (`adiabatic`, `radiative`, `convective`) and, for mechanical
  runs, (`clamped`, `traction_free`); note that radiative/convective BCs require extra material
  properties (see validator).
- **Numerical configuration** — time-stepping method (`forward_euler`, `rk_third_order`,
  `rk_fourth_order`), `duration`, `time_step`; discretization `fe_degree` and `quadrature`;
  mesh `refinement`.
- **Diagnostics / outputs** — `post_processor.filename_prefix`, output interval; whether
  temperature-gradient / cooling-rate or microstructure export is needed.
- **Parameter study / advanced mode** — use only explicitly requested variations; advanced modes
  require a version-matched reference or user-provided specification.

## Project defaults (apply unless the user says otherwise)

- `geometry.material_deposition` **true**, with `material_deposition_method` `scan_paths`; supply
  `deposition_length`, `deposition_height`, `deposition_width` (3D) and `deposition_lead_time`
  (required by the validator). Choose reasonable values tied to the beam (e.g. length/width near
  the beam diameter, height near the layer thickness) and list them as assumptions.
- `refinement.n_refinements` **0** (no refinement).
- `discretization.thermal.fe_degree` **1**. The Python validator only accept 1-5 ("fe_degree should be between 1 and 5"), so 1, the lowest
  valid degree, is used.
- Any default is overridden by an explicit user value.

## Conventions

- **Units are SI** throughout (metres, seconds, kelvin, watts, kg/m³, J/kg·K, W/m·K) unless a
  top-level `units` block overrides a specific quantity (1.1+ allows mesh / heat-source power /
  velocity / scan-path units to be declared). State units on every physical value; do not bury
  constants inside a line without a comment.
- **Cross-checks**: every state present defines density, specific heat, and thermal conductivity;
  diagnostic fields exist; boundary conditions match enabled physics and include required material
  properties. Use the scan-path file supplied by the user, and request confirmation of domain/path
  consistency if it is not established; do not edit the path file.
- Read `references/parameter-checklist.md` for the full field list on a new case.

## Validation

- **Mandatory:** as soon as the input file is written (and again after every edit), run the
  Adamantine Utils Python validator on it before reporting the file as ready. Never skip this
  step or defer it to the user. If the script is not found (try `find / -name
  validate_input_database.py`), say so explicitly and report the input as unvalidated. If it
  fails, fix the reported errors and rerun until it passes, or report the remaining errors.
  Always state the command, the result, and that it checks structure only.
- Save JSON and run the Adamantine Utils validator. From a checkout of
  the utility repository, its documented invocation is
  `python3 adamantine_utils/validate_input_database/validate_input_database.py path/to/input.json`.
  Record whether it passed and include any reported errors. Do not call a pass proof of runtime
  success: the script checks structural rules, not material-property function syntax or physical
  validity. Its current `main` branch also accepts newer options such as `displacement`; for this
  1.1 agent, reject any key or enum that the 1.1 release does not support even if that script
  accepts it.
- The scan-path file is supplied by the user; confirm its reference and format are present. The
  mesh file (if imported) is also supplied by the user.
- Entities are consistent: every state/material a source or boundary relies on is defined; every
  boundary condition's required material properties are present.
- Report time-step and mesh-resolution checks only against an approved bound or reference. When
  none is available, identify these as unresolved review items, not as passed checks.
- Report any unverified scientific assumptions.

## Output behavior

- Save the finished input as a clearly named `.json` file in the workspace when file creation is
  available; otherwise provide the complete file contents. Do not create companion scan-path files.
- Report the generated configuration (physics, geometry, materials, source/scan path, boundary
  conditions, time stepping, diagnostics) concisely.
- Identify the external files the input references and any assumptions made.
- Do not launch or submit anything. Hand the input to the validator skill for structural review
  when available, and report remaining scientific checks and missing references.
