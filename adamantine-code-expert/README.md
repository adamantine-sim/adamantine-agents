# adamantine code-expert bundle

A code-expert agent bundle for [`adamantine`](https://github.com/adamantine-sim/adamantine), an
open-source thermomechanical finite-element code for additive manufacturing (deal.II / Kokkos /
Trilinos / ArborX). The lab (ORNL) authors the expertise here; Rescale wraps it into a deployed
agent and points the execution step at Rescale jobs.

> **This is a BASELINE draft.** Rescale populated it from the public adamantine docs and source so
> the ORNL developer starts from something, not a blank template. Read **`GAP-LIST.md`** first —
> it lays out, section by section, what is grounded in official material and what is a `LAB TODO`
> that needs ORNL's judgment.

## Layout

```
adamantine/
├── README.md                       ← you are here
├── GAP-LIST.md                     ← grounded vs. lab-TODO, section by section (read first)
├── AGENT-DEFINITION.md             ← role, scope, grounding priority, behavior → agent system prompt
├── resourcing-notes.md             ← run command, CPU/GPU, sizing, walltime
├── skills/
│   ├── adamantine-input-generator/ ← build a valid input file (adapts a golden deck)
│   └── adamantine-input-validator/ ← catch bad inputs before submission (+ flawed-decks test set)
└── grounding/
    └── golden-decks/                     ← 5 vendored known-good decks: thermal_2d_basic,
                                             thermal_3d_deposition, thermomechanical_3d,
                                             electron_beam_2d_units, five_axis_3d
```

## How this bundle is grounded

Two sources carried most of the fill-in:
- The **input-file reference** on the docs site and the **example deck** (`applications/input.info`).
- adamantine's **own startup validator** (`source/validate_input_database.cc`), which defines the
  input schema and the structural rules exactly — transcribed into the validator's "code-enforced"
  rule group.

The docs also ship worked examples and the repo has representative test decks, so five golden
decks are vendored (2D thermal, 3D thermal + deposition, 3D thermo-mechanical, 2D electron-beam +
units, 3D event-series five-axis). What the official material does **not** carry — alloy property
sets, numerical-stability and resolution thresholds, core/walltime sizing, and golden decks for
cases it doesn't exemplify (imported mesh, data assimilation) — is marked `LAB TODO` throughout
and summarized in `GAP-LIST.md`.

## Separately: make adamantine a clean Rescale job

Bundle quality can't help a code that won't run cleanly as a job. See
`../../authoring-guide/lab-handoff-rescale-integration.md` for the "clean Rescale job" checklist
and the scoping questions to answer back to Rescale.
