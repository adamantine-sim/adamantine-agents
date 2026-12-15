# Adamantine input-writer bundle — status and required project inputs

This file records what the agent can do from its references and what it must ask the project to
provide. It must never fill project-specific scientific values by guessing.

**Status:** the agent targets Adamantine 1.1 and writes JSON by default. The user must provide the
scan-path file and identify the requested alloy/material record. The agent reads material data from
MIST and asks for missing required properties. Project-specific validation bounds remain optional;
without them, quantitative stability/resolution checks stay review-required.

Grounding tags: **[Grounded]** = taken directly from docs/repo. **[Project input]** = must be
provided by the user or an approved project source; it is not inferable from public documentation.

---

## AGENT-DEFINITION.md — [Grounded]
- Focuses on writing Adamantine input files and explicitly excludes running jobs and scan-path
  authoring. Advanced cases require a version-matched reference or user specification.

## resourcing-notes.md — [Out of scope]
- Retained as legacy reference. The input-writing agent does not select hardware, estimate
  walltime/cost, or submit jobs, so no project sizing recommendations are needed for this agent.

## skills/adamantine-input-generator/ — [Grounded] workflow; project inputs requested when missing
- **Grounded:** the workflow and parameter checklist target 1.1. The vendored decks were copied
  from development `master`, so they are layout references only until checked against 1.1. Five
  examples cover 2D thermal, 3D thermal + deposition, 3D thermo-mechanical, 2D electron-beam +
  units, and development-snapshot event-series five-axis.
- The skill uses a matching 1.1 release example where available, and otherwise builds from the 1.1
  schema when required facts are known. It references the user's scan-path file and does not author
  it. Material values come from MIST, with provenance retained and missing powder/mechanical values
  requested rather than inferred.

## skills/adamantine-input-validator/ — [Grounded] structural rules; other checks require references
- **Grounded (high confidence):** **Group 1** of `validation-rules.md` is grounded in the
  Adamantine 1.1 C++ validator. The Python JSON validator is a useful structural precheck, but its
  current `main` accepts some post-1.1 features; the 1.1 C++ schema is authoritative.
- **Key finding:** adamantine runs this validator itself at startup and aborts on these errors.
  So Group 1's value is *failing fast before submission*, not uniqueness. **The code checks no
  physics, stability, or resolution** — that gap (Group 2) is where the lab's validator earns its
  keep.
- The Python validator checks JSON structure, not material-property polynomial contents or
  physical validity. Public sources provide no approved stability constant, resolution threshold, or
  process power bands. These are REVIEW REQUIRED unless a project-approved bound or dataset is
  supplied; MIST is the material-data source.

## skills/adamantine-input-validator/flawed-decks/ — [Partial]
- **Grounded / seeded:** two complete flawed decks (`dim=4`; `absorption_efficiency=1.5`), both
  tied to code asserts, with `expected.md`. Enough to exercise the validator end-to-end.
- No catch-rate target is claimed for physics/stability cases without approved thresholds and
  expected results. The current fixtures exercise two code-enforced structural faults.

## grounding/ — [Grounded] examples; additional project references are optional inputs
- **Vendored:** five development-snapshot example decks with provenance notes; they are not
  certified for the Adamantine 1.1 target —
  `thermal_2d_basic/` (`applications/input.info`), `thermal_3d_deposition/` (the documented
  "Thermal Simulation" example, `demo_316_short.info`), `thermomechanical_3d/`
  (`thermoelastic_bare_plate.info`), `electron_beam_2d_units/` (`integration_2d_units.info`), and
  `five_axis_3d/` (`five_axis.info`); pointers to the docs, repo schema, tutorials, and the other
  documented `tests/data/` examples (data assimilation, AMR, anisotropic, imported mesh).
- No unsupported case is presented as a validated template. Users may add version-matched decks,
  approved alloy datasets, or internal technical references as available.

---

## Required project inputs
- **Scan-path file** — supplied by the user, with a filename and format (`segment` or
  `event_series`) for each beam.
- **Material identity / MIST record** — needed to retrieve relevant values; MIST omissions leave
  required Adamantine 1.1 properties unresolved.
- **Project validation bounds**, if quantitative stability, resolution, or process-plausibility
  judgments are wanted. Without them, the validator reports REVIEW REQUIRED.
