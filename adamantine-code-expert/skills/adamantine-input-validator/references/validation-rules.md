# adamantine validation rules

Full rule set for static validation of an adamantine input file. Two groups:

1. **Code-enforced** — adamantine's own `validate_input_database` (`source/validate_input_database.cc`)
   rejects these at startup. The validator should still check them so the job fails *before*
   submission instead of after launch. These are verbatim-grounded in the source; severity is
   HARD (the code aborts).
2. **Lab value-added** — physics plausibility, numerical stability, and resolution the code does
   **not** check. This is where the agent prevents wasted compute. Thresholds marked `LAB TODO`
   need ORNL's numbers — the public docs do not give them.

> Ranges here are sanity bounds to flag the suspicious, then reason — not hard physics limits.

## Group 1 — Code-enforced (HARD; grounded in source)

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

## Group 2 — Lab value-added (NOT checked by the code; prevents wasted compute)

| # | Check | Severity | Note |
|---|-------|----------|------|
| A | **Explicit time-step stability.** `forward_euler` / RK are explicit; the heat equation needs `time_step ≲ C · dx² / α` (α = thermal diffusivity = k/(ρ·cₚ), dx = smallest cell on the refined beam path). Flag a `time_step` that violates it. | HARD | LAB TODO: pin the constant C and whether it is applied at the finest refined level. This diffusive-stability limit is standard for explicit schemes but adamantine does not enforce it. |
| B | **Mesh resolution vs. melt-pool / beam scale.** Cell size on the beam path should resolve the heat-source `diameter`/`depth` and the melt-pool width. Flag `n_refinements` too low for the beam size. | SOFT→HARD | LAB TODO: ORNL sets the minimum cells-per-beam-radius it trusts. |
| C | **Material-property plausibility.** Density, specific heat, conductivity, solidus/liquidus/latent-heat, and (mechanical) Lamé/elastic-limit values within physical ranges for the stated alloy; `solidus < liquidus`. | SOFT (HARD if clearly nonphysical) | LAB TODO: ORNL supplies vetted per-alloy ranges (e.g. 316L, Ti-6Al-4V, Inconel 625/718). |
| D | **Beam power / absorption plausibility.** `max_power` and `absorption_efficiency` consistent with the process (laser PBF vs. DED vs. electron beam). | SOFT | LAB TODO: ORNL sets typical power bands per process. |
| E | **Domain contains the scan path.** Every (x,y,z) in the scan-path file lies within the mesh domain bounds; the heat-source footprint does not start outside the part. | HARD | Requires reading the scan-path file alongside `geometry`. |
| F | **Referenced files present as job inputs.** `scan_path_file` (every beam) and `mesh_file` (if `import_mesh`) are listed among the uploaded job inputs. | HARD | The run fails to find them otherwise. |
| G | **Duration vs. scan path.** `time_stepping.duration` (or `scan_path_for_duration`) covers the intended scan; `time_steps_between_output` yields enough frames to be useful. | SOFT | — |

## Reporting

Group findings HARD first, then SOFT. For each: what / where (key) / why / fix. Conclude with a
single verdict: **BLOCK** (any unresolved HARD) or **CLEAR-WITH-NOTES** (only SOFT remain), plus
the standing limitation that runtime/API-construction errors cannot be caught statically.

## Notes for the lab (authoring)

- Groups 1 is complete against the current source and is HIGH confidence — it is transcribed from
  `validate_input_database`. Re-check it if ORNL pins to a different adamantine version (the
  asserts change between releases; see `CHANGELOG.md`).
- Group 2 is the real lab deliverable: the code enforces none of it, and the thresholds are the
  domain knowledge only ORNL has. Replace every `LAB TODO` with a concrete number and a source.
