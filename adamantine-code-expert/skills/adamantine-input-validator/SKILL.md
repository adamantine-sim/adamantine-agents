---
name: adamantine-input-validator
description: Review an Adamantine input file for schema errors, missing references, and unresolved physical or numerical questions before a run. Explain findings and suggest fixes. Use when preparing an input for review or when asked whether its structure is valid.
---

# adamantine input validation

> The code-enforced rules below are grounded in `release/1.1/source/validate_input_database.cc`. The public
> sources do not establish project-specific physical plausibility or stability thresholds, so
> report those as review requirements unless an approved bound is supplied.

## Scope and honest limits

Given an Adamantine input file, review its structure and surface unresolved scientific checks.
Static review alone cannot decide whether a simulation is safe to submit. Validation here is
**static**: you read the input and reason about it; you do not build or step the simulation.

Two things matter about adamantine specifically:

- **adamantine validates its own input at startup.** `validate_input_database` runs before the
  simulation and aborts on a structural/enum/required-field error (see "Code-enforced rules"
  below). So those errors will be caught *eventually* — but only after the job launches and burns
  queue + startup time. Catching them here, before submission, is still worth it.
- **The code does NOT check physics or numerical stability.** This skill has no universal,
  validated cutoffs for physical plausibility, explicit time-step stability, or mesh adequacy. Use
  project-approved references or report these as requiring expert review.

Findings fall into three categories:

- **Catchable here (your job):** structural errors the code would also reject and clear
  contradictions. Physical plausibility, time-step stability, and mesh adequacy require approved
  bounds. Path/domain fit requires the user-supplied scan-path file and geometry; never edit that
  file.
- **NOT catchable by static review (state the limitation):** errors that only surface at runtime — a mesh
  file that fails to import, a property table the `MaterialProperty` class rejects, or
  divergence that only appears once the solve runs. Say so; do not claim an input is guaranteed
  to run.

## Platform runtime rules (Rescale-supplied pointer — leave in place)

> Rescale fills in and maintains this pointer at integration time. Do **not** author sandbox or
> file-handling mechanics here (which artifact to validate, how inputs are handed between skills,
> identity-check discipline) — those live in a Rescale-owned runtime-conventions reference the
> agent reads at runtime. Keep this marker; keep the skill body physics-only.

## Validation rules

See `references/validation-rules.md` for the full rule set, split into **code-enforced** rules and
**additional review** items (physics / stability / resolution the code does not check). At
minimum, check:

For JSON input, run Adamantine Utils' `validate_input_database` script when available:

```text
python3 <adamantine-utils-checkout>/adamantine_utils/validate_input_database/validate_input_database.py <input.json>
```

The script parses JSON and applies structural checks; a successful result is not a guarantee that
Adamantine will run the simulation. Its documentation explicitly excludes material-property table
and polynomial contents. The current `main` branch also accepts newer features such as
`displacement` boundary conditions that are not accepted by Adamantine 1.1. For this agent, apply
the 1.1 schema check as well; reject post-1.1 features even if the Python script accepts them. If
the utility is unavailable, say it was not run rather than claiming its validation passed.

- **Required fields & enums** present and valid for the enabled physics (code-enforced).
- **Boundary ↔ physics ↔ materials consistency:** a thermal run has a thermal BC; a mechanical
  run has a mechanical BC with at least one `clamped` boundary; radiative BCs require
  `emissivity` + `radiation_temperature_infty`; convective BCs require
  `convection_heat_transfer_coef` + `convection_temperature_infty` (code-enforced).
- **Material states complete:** every present state defines density, specific heat, and thermal
  conductivity (x and z, plus y in 3D) (code-enforced).
- **Ranges:** code-enforced ranges include `absorption_efficiency` in [0,1], `depth` ≥ 0,
  `fe_degree` in 1–5, `time_step` ≥ 0, and `dim` ∈ {2,3}. Material plausibility and process
  suitability require an approved dataset or range.
- **Numerical stability:** report for expert review unless an approved bound or reference case
  applies. Do not mark stable from a generic cutoff.
- **Resolution:** report for expert review unless an approved bound or reference case applies. Do
  not mark adequate from a generic cutoff.
- **Geometry:** compare the user-supplied scan path with the stated geometry when its format and
  coordinates can be inspected; never create or modify scan-path data.
- **Referenced files:** check that the user supplied the referenced file and that
  a mesh file is supplied when `import_mesh` is true.

## Output

For each issue: **what** is wrong, **where** (file + input-tree key, e.g.
`time_stepping.time_step`), **why** it is a problem, and the **suggested fix**. Classify each as:

- **HARD** — rejected by the startup check, has a missing required file/field, or contradicts an
  explicit user requirement: block handoff until fixed.
- **SOFT** — a documented concern without blocking evidence; surface it and let the user decide.
- **REVIEW REQUIRED** — needs a project-approved bound, source, or user confirmation.

Report whether code-enforced checks passed and list unresolved review requirements. Do not declare
the input physically valid, stable, or ready to run from static review alone. Never clear an input
with an unresolved HARD failure.

## Self-measurement

The `flawed-decks/` directory holds deliberately broken inputs, each paired with its defect. When
asked to self-check, evaluate the seeded structural examples and report their catch rate. Do not
claim a target catch rate for physical or stability cases without lab-authored expected results and
approved thresholds.
