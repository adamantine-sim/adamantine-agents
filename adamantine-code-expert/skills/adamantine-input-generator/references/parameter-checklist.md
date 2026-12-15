# adamantine input parameter checklist

> Reference for the Adamantine 1.1 input-generator skill — fields, units, and allowed values are
> grounded in the 1.1 release input reference and schema. Do not include fields first added after
> 1.1. Defaults and ranges absent from the sources remain unspecified.

Use JSON (`.json`) by default so the Python validator can read the input; INFO (`.info`) is also
accepted by Adamantine when requested.
Sections marked **(required)** must be present.

## geometry (required)
- `dim` — 2 or 3.
- `import_mesh` — true/false.
  - If true: `mesh_file`; `mesh_format` (`abaqus`, `assimp`, `unv`, `ucd`, `dbmesh`, `gmsh`,
    `tecplot`, `xda`, `vtk`, `vtu`, `exodus`, or `default`); `reset_material_id` (default false).
  - If false: `length`, `height` [m]; `width` [m] (3D only); `length_origin` / `height_origin` /
    `width_origin` (default 0); `length_divisions` / `height_divisions` / `width_divisions`
    (default 10).
- `material_height` [m] (default 1e9).
- `use_powder` (default false); if true, `powder_layer` thickness [m] (must be ≥ 0).
- `material_deposition` (default false); `material_deposition_method` (`file` or `scan_paths`).
  For `scan_paths`: `deposition_length`, `deposition_height` [m], `deposition_width` [m] (3D),
  `deposition_lead_time` [s] (all required); optional `deposition_time`.
- Note: `mesh_scale_factor` was removed in 1.1 — use the `units.mesh` key instead.

## physics (required)
- `thermal` — true/false. `mechanical` — true/false. Both true ⇒ coupled thermo-mechanics.
  At least one must be true.

## boundary (required)
- `type` — comma-separated list of: thermal `adiabatic` | `radiative` | `convective`; mechanical
  (1.1+) `clamped` | `traction_free`.
- `adiabatic` cannot be combined with another thermal BC; `clamped` and `traction_free` cannot be
  combined with each other. A thermal run needs a thermal BC; a mechanical run needs a mechanical
  BC and at least one `clamped` boundary.
- Per-face `boundary_X` / `printed_surface` sub-trees (1.1+), each with its own `type`.

## refinement (required)
- `n_refinements` (default 2) — times the cells on the beam path are refined.
- `coarsen_after_beam` (default false); `time_steps_between_refinement` (default 2).
- Note: `beam_cutoff` was removed in 1.1.

## materials (required)
- `n_materials`; `property_format` (`table` or `polynomial`); `initial_temperature` [K]
  (default 300); `new_material_temperature` [K] (default 300).
- Use MIST records as the preferred source for material values; see `materials-from-mist.md` for
  mappings, provenance requirements, and missing-state rules.
- `material_<id>.<state>` where `<state>` is `solid`, `powder`, or `liquid` — at least one state
  required per material. Each present state **must** define `density` [kg/m³], `specific_heat`
  [J/(kg·K)], `thermal_conductivity_x` and `thermal_conductivity_z` [W/(m·K)]; `thermal_conductivity_y`
  is also required when `dim` = 3.
- Optional per-state properties: `emissivity`; `convection_heat_transfer_coef` [W/(m²·K)];
  and the mechanical set — `lame_first_parameter` [Pa], `lame_second_parameter` [Pa],
  `thermal_expansion_coef` [1/K], `plastic_modulus` [Pa], `isotropic_hardening` (0–1),
  `elastic_limit` [Pa].
- Per-material phase-change / BC scalars: `solidus` [K], `liquidus` [K], `latent_heat` [J/kg];
  `radiation_temperature_infty` [K] (required if any radiative BC);
  `convection_temperature_infty` [K] (required if any convective BC).
- Property value syntax: `polynomial` = `c0,c1,c2` (ascending powers of T); `table` =
  `T1,v1|T2,v2|...` with ascending temperatures.
- Alloy property values are case- and source-dependent and are not supplied by this schema
  checklist. Use a user-provided or project-approved property dataset for the requested alloy and
  temperature range. If none is available, ask the user; never copy another alloy's values or
  infer a full material model from a nominal alloy name.

## sources (required)
- `n_beams`; `print_heat_input` (1.1+, default false).
- Per beam `beam_<id>`: `type` (`goldak` | `electron_beam` | `gaussian` | `cube`);
  `scan_path_file`; `scan_path_file_format` (`segment` | `event_series`); `max_power` [W];
  `depth` [m] (≥ 0); `diameter` [m] (default 2e-3); `absorption_efficiency` (0–1 — for an
  electron beam, equivalent to energy-conversion × control efficiency).
- `gaussian` beams also require `A` and `B` (axial-shape exponent parameters).

## time_stepping (required)
- `method` — `forward_euler` | `rk_third_order` | `rk_fourth_order` (all explicit; implicit
  methods were removed in 1.1).
- `duration` [s] (≥ 0); `time.scan_path_for_duration` (default false) controls duration-from-path
  behavior in Adamantine 1.1.
- `time_step` [s] (≥ 0).

## discretization (required)
- `thermal.fe_degree` (1–5) and `thermal.quadrature` (`gauss` | `lobatto`, default `gauss`) — if
  `physics.thermal`.
- `mechanical.fe_degree` — if `physics.mechanical`.

## post_processor (required)
- `filename_prefix` (required); `time_steps_between_output` (default 1);
  `additional_output_refinement` (default 0); `output_on_data_assimilation` (1.1+, default true).
- Output is a ParaView/VisIt `.pvd` collection (plus `.vtu` files).

## memory_space (optional)
- `device` (GPU, via Kokkos) or `host` (CPU). Default `host`. See `resourcing-notes.md`.

## units (optional, 1.1+)
- `mesh` (`millimeter` | `centimeter` | `inch` | `meter`); `heat_source.power`
  (`milliwatt` | `watt`); `heat_source.velocity`
  (`millimeter/second` | `centimeter/second` | `meter/second`); plus `dimension` / `scan_path`.
  When unset, values are SI.

## data_assimilation (optional)
- `assimilate_data` (default false); `localization_cutoff_function`
  (`gaspari_cohn` | `step_function` | `none`, default `none`); `localization_cutoff_distance`
  (default ∞); `augment_with_beam_0_absorption` / `augment_with_beam_0_max_power` (default false);
  GMRES `solver` settings (`max_number_of_temp_vectors`, `max_iterations`,
  `convergence_tolerance` ≥ 0).

## ensemble (optional)
- `ensemble_simulation` (default false); `ensemble_size` (default 5); `variable_stddev` (1.1+).

## experiment (optional)
- `read_in_experimental_data`; `file`; `format` (`point_cloud` | `ray`); `first_frame` /
  `last_frame` (last ≥ first); `first_camera_id` / `last_camera_id` (last ≥ first); `log_filename`.

## Other optional sections
- `microstructure` (`filename_prefix`, 1.1+); `profiling` (`timer`, `caliper`); `checkpoint` /
  `restart`; `verbose_output` (default false).

## Parameter studies
- Change only parameters the user explicitly identifies. The input writer does not select
  experimental-design variables or author scan-path changes; scan speed and path geometry are
  carried by the user-supplied scan-path file. For any requested sweep, ask which input keys should
  vary and use the user's specified bounds and values.
