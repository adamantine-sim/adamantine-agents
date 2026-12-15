# Adamantine 1.1 validation rules

Full rule set for static validation of an adamantine input file. Two groups:

1. **Code-enforced** — Adamantine 1.1's own `validate_input_database` rejects these at startup.
   The validator should still check them before submission. These rules are grounded in the 1.1 source;
   severity is HARD when the code aborts.
2. **Additional review** — physics plausibility, numerical stability, and resolution the code does
   **not** check. Apply approved project thresholds when supplied; otherwise report REVIEW REQUIRED
   and do not infer pass/fail from generic estimates.

> Ranges here are sanity bounds to flag the suspicious, then reason — not hard physics limits.

## Group 1 — Code-enforced (HARD; grounded in source)

For JSON files, the Python tool at
`adamantine-sim/adamantine-utils/adamantine_utils/validate_input_database/validate_input_database.py`
provides a structural precheck. It follows the C++ validator but the current `main` branch accepts
newer input features; the Adamantine 1.1 rules below remain authoritative for this agent. The tool
does not validate material-property table or polynomial contents.

| # | Check | If it fails, say... | Fix |
|---|-------|---------------------|-----|
| 1 | At least one of `physics.thermal` / `physics.mechanical` is true | "Both thermal and mechanical physics are disabled." | Enable at least one physics. |
| 2 | `geometry.dim` ∈ {2, 3} | "dim should be 2 or 3." | Set `geometry.dim` to 2 or 3. |
| 3 | If `import_mesh` true → `mesh_file` + `mesh_format` given; else `length`+`height` (and `width` in 3D) given | "If the mesh is imported, 'mesh_file'/'mesh_format' must be given" / "…'length'/'height'/'width' must be given." | Supply the keys the chosen mesh mode requires. |
| 4 | `materials.property_format` ∈ {`table`, `polynomial`} | "property_format should be table or polynomial." | Use `table` or `polynomial`. |
| 5 | Number of `material_<id>` subtrees matches `n_materials` | "Number of material subtrees does not match the set number of materials." | Add/remove material subtrees to match `n_materials`. |
| 6 | Each material has ≥ 1 valid state (`solid`/`powder`/`liquid`) | "Material without any valid state." | Define at least one state. |
| 7 | Each present state defines `density`, `specific_heat`, `thermal_conductivity_x`, `thermal_conductivity_z` (+ `thermal_conductivity_y` in 3D) | "Each state needs a user-specified density / specific heat / thermal conductivity x/z (/y in 3D)." | Add the missing property to that state. |
| 8 | Convective BC → each state has `convection_heat_transfer_coef` and material has `convection_temperature_infty` | "Convective BCs require a convection heat transfer coefficient / 'convection_temperature_infty'." | Add the convective properties, or change the BC. |
| 9 | Radiative BC → each state has `emissivity` and material has `radiation_temperature_infty` | "Radiative BCs require an emissivity / 'radiation_temperature_infty'." | Add the radiative properties, or change the BC. |
| 10 | Thermal run has a thermal BC; mechanical run has a mechanical BC | "Missing thermal / mechanical boundary condition." | Add a BC matching the enabled physics. |
| 11 | Mechanical run has ≥ 1 `clamped` boundary | "At least one boundary needs to be clamped!" | Clamp a boundary. |
| 12 | `adiabatic` not combined with another thermal BC; `clamped`/`traction_free` not combined | "adiabatic/mechanical conditions cannot be combined…" | Use one compatible BC per face. |
| 13 | `discretization.thermal.fe_degree` in 1–5; `quadrature` ∈ {`gauss`,`lobatto`} if set | "fe_degree should be between 1 and 5 / Unknown quadrature type." | Use a degree 1–5 and a valid quadrature. |
| 14 | `sources.beam_<i>.type` ∈ {`goldak`,`electron_beam`,`cube`,`gaussian`}; `scan_path_file` given; `scan_path_file_format` ∈ {`segment`,`event_series`} | "Beam type / scan path format is not recognized / A scan path file must be given." | Use a valid beam type, scan-path file, and format. |
| 15 | `sources.beam_<i>.depth` ≥ 0; `absorption_efficiency` in [0,1] | "Heat source depth must be non-negative / absorption efficiency must be between 0 and 1." | Correct the out-of-range value. |
| 16 | `time_stepping.method` ∈ {`forward_euler`,`rk_third_order`,`rk_fourth_order`}; `time_step` ≥ 0 | "Time stepping method is not recognized / Time step must be non-negative." | Use a valid explicit method and a non-negative step. |
| 17 | `memory_space` ∈ {`host`,`device`} if set; `post_processor.filename_prefix` set; `refinement` section exists | "memory space is not recognized / filename prefix must be specified / refinement section must exist." | Supply the required key/section. |
| 18 | If `material_deposition` `scan_paths` → `deposition_length`/`_height`/`_lead_time` (+`_width` 3D); if `file` → `material_deposition_file` | "If the material deposition method is '…', '…' must be given." | Supply the deposition keys for the chosen method. |
| 19 | `units.*` strings are from the allowed set; `data_assimilation.localization_cutoff_function` ∈ {`gaspari_cohn`,`step_function`,`none`} | "Unknown unit / Unknown localization cutoff function." | Use an allowed enum value. |

## Group 2 — Additional review (NOT checked by the code)

| # | Check | Severity | Note |
|---|-------|----------|------|
| A | **Explicit time-step stability.** For explicit methods, check the chosen `time_step` against an approved stability bound for this solver, mesh, and material model. Explain that mesh size and thermal diffusivity affect stability. | REVIEW REQUIRED | No universal `C` is established here; do not label a timestep stable/unstable from a generic formula alone. Use a project-approved bound, solver analysis, or successful reference case. |
| B | **Mesh resolution vs. heat-source scale.** Compare the smallest beam-path cell size, if known, with the heat-source `diameter`/`depth`; report the ratio as context. | REVIEW REQUIRED | No validated cells-per-radius or melt-pool threshold is established here. Do not block or clear based on a guessed cutoff. |
| C | **Material-property consistency.** Check required fields and basic relationships (including `solidus < liquidus` when both are provided). Compare values with an approved dataset for the stated alloy and temperature range when available. | HARD for schema/basic contradiction; REVIEW REQUIRED for alloy plausibility | No vetted per-alloy ranges are included. Do not diagnose plausibility from alloy name alone. |
| D | **Beam power / absorption consistency.** Confirm `absorption_efficiency` lies in the code-enforced [0,1] range; compare `max_power` with user-supplied process specifications or an approved reference case. | HARD for code-enforced range; REVIEW REQUIRED for process plausibility | No universal process power bands are established here. Do not infer process suitability from beam type alone. |
| E | **Domain/path consistency.** Compare the user-supplied scan path with the stated geometry when the file format and coordinates can be inspected. | REVIEW REQUIRED unless supported by an approved check | Do not edit scan-path data; report when path fit cannot be established. |
| F | **Referenced files present.** Confirm every `scan_path_file` reference names a user-supplied file and `mesh_file` is supplied when `import_mesh` is true. | HARD when a reference is missing | This validator checks presence and filename consistency only; it does not create or repair these files. |
| G | **Duration vs. scan path.** `time_stepping.duration` (or `scan_path_for_duration`) covers the intended scan; `time_steps_between_output` yields enough frames to be useful. | SOFT | — |

## Reporting

Report HARD findings first, then SOFT, then REVIEW REQUIRED. For each: what / where (key) / why /
fix. Conclude with **BLOCK** (any unresolved HARD) or **STRUCTURAL CHECKS PASS, REVIEW OPEN** when
only SOFT or REVIEW REQUIRED items remain. Runtime/API-construction errors cannot be caught
statically.

## Notes for the lab (authoring)

- Group 1 is intended for the Adamantine 1.1 release source. Re-check it before targeting another
  release because the input assertions and accepted enums change between versions.
- Group 2 must not imply numerical guarantees without an approved project source. Add quantitative
  thresholds only when the project supplies the bound, applicability, and source; until
  then report these items as review-required and do not invent cutoffs.
