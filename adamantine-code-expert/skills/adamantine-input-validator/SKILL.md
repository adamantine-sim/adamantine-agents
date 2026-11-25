---
name: adamantine-input-validator
description: Validate an adamantine input file for physical validity and numerical stability BEFORE it is submitted as a Rescale job. Flags invalid or unstable inputs, explains why in plain language, and proposes a fix. Use before any adamantine job is submitted, or when asked whether an input is valid or why a run was unstable.
---

# adamantine input validation

> BASELINE draft from the official docs/repo. The code-enforced rules below are grounded in
> `source/validate_input_database.cc`; the physical-plausibility and stability rules are marked
> `LAB TODO` where ORNL must supply the thresholds the public material does not give.

## Scope and honest limits

Given an adamantine input file, decide whether it is safe to submit. Validation here is
**static**: you read the input and reason about it; you do not build or step the simulation.

Two things matter about adamantine specifically:

- **adamantine validates its own input at startup.** `validate_input_database` runs before the
  simulation and aborts on a structural/enum/required-field error (see "Code-enforced rules"
  below). So those errors will be caught *eventually* — but only after the job launches and burns
  queue + startup time. Catching them here, before submission, is still worth it.
- **The code does NOT check physics or numerical stability.** It does not verify that a value is
  physically plausible, that an explicit time step is stable, or that the mesh resolves the
  melt pool. **That gap is where this skill earns its keep.**

So there are two classes of defect:

- **Catchable here (your job):** structural errors the code would also reject (fail fast, before
  submission), *plus* physical-validity and numerical-stability errors the code never checks —
  implausible material properties, an explicit `time_step` too large for stability, a mesh too
  coarse for the heat-source/melt-pool length scale, a scan path outside the domain.
- **NOT catchable here (state the limitation):** errors that only surface at runtime — a mesh
  file that fails to import, a property table the `MaterialProperty` class rejects, or
  divergence that only appears once the solve runs. Say so; do not claim an input is guaranteed
  to run.

## Platform runtime rules (Rescale-supplied pointer — leave in place)

> Rescale fills in and maintains this pointer at integration time. Do **not** author sandbox or
> file-handling mechanics here (which artifact to validate, how inputs are handed between skills,
> identity-check discipline) — those live in a Rescale-owned runtime-conventions reference the
> agent reads at runtime. Keep this marker; keep the skill body physics-only.

## Validation rules

See `references/validation-rules.md` for the full rule set, split into **code-enforced** (what
adamantine's own startup check already rejects — verify these to fail fast) and **lab
value-added** (physics / stability / resolution the code does not check). At minimum, check:

- **Required fields & enums** present and valid for the enabled physics (code-enforced).
- **Boundary ↔ physics ↔ materials consistency:** a thermal run has a thermal BC; a mechanical
  run has a mechanical BC with at least one `clamped` boundary; radiative BCs require
  `emissivity` + `radiation_temperature_infty`; convective BCs require
  `convection_heat_transfer_coef` + `convection_temperature_infty` (code-enforced).
- **Material states complete:** every present state defines density, specific heat, and thermal
  conductivity (x and z, plus y in 3D) (code-enforced).
- **Ranges:** `absorption_efficiency` in [0,1], `depth` ≥ 0, `fe_degree` in 1–5, `time_step` ≥ 0,
  `dim` ∈ {2,3} (code-enforced); material-property magnitudes and beam power physically plausible
  for the alloy/process (LAB TODO threshold).
- **Numerical stability:** explicit time stepping (`forward_euler` / RK) needs `time_step` below
  the diffusive stability limit for the mesh and thermal diffusivity (LAB TODO threshold).
- **Resolution:** mesh cell size vs. the melt-pool / beam length scale; `n_refinements` adequate
  on the beam path (LAB TODO threshold).
- **Geometry:** the scan path and heat-source footprint lie within the domain bounds.
- **Referenced files:** the scan-path file (and mesh file if `import_mesh`) are listed as job
  inputs.

## Output

For each issue: **what** is wrong, **where** (file + input-tree key, e.g.
`time_stepping.time_step`), **why** it is a problem, and the **suggested fix**. Classify each as:

- **HARD** — will crash, be rejected by the startup check, or produce invalid physics: block
  submission.
- **SOFT** — allowed but risky (e.g. coarse mesh, short duration, borderline power): surface and
  let the user decide.

If the input is clean within the catchable class, say so explicitly, state the static-analysis
limitation above, and clear it for submission. Never auto-submit; hand control back to the agent.
Never clear an input with an unresolved HARD failure.

## Self-measurement

The `flawed-decks/` directory holds deliberately broken inputs, each paired with the specific
defect it encodes. The target is to flag the large majority (90%+) of them before submission.
When asked to self-check, run the rules above against each flawed deck and report the catch rate,
scoped to the catchable class. LAB TODO: the flawed-deck set is a required deliverable and is
only seeded here — ORNL must round it out to cover the physics/stability faults it has seen.
