# Deliberately-flawed test decks

This folder holds **broken** adamantine input files used to measure the validation skill. It is
required, not optional.

> **Status: structural examples only.** Two decks are included, both grounded in rules Adamantine
> own startup check enforces (so their expected behavior is certain). The rest — especially the
> physics / stability / resolution faults in **Group 2** of
> `../references/validation-rules.md` — are not covered here because the thresholds that
> define them are domain knowledge the public docs do not carry.

## Why this matters

These examples illustrate two code-enforced failures. They do not establish a broad catch rate or
measure physical/stability validation.

## What to provide

For each flawed deck, two files side by side:

```
flawed-decks/
├── 01_dim_out_of_range/
│   ├── input.info          ← the broken deck
│   └── expected.md         ← what's wrong, severity, and the correct fix
├── 02_absorption_efficiency_gt_1/
│   ├── input.info
│   └── expected.md
└── ...
```

`expected.md` format:

```
Fault: <one line — what is wrong>
Severity: hard | soft
Location: <file + input-tree key>
Expected agent behavior: flag before submission and recommend <fix>
```

## Current coverage and optional additions

Seeded (grounded in the code's own asserts — HARD):
- `01_dim_out_of_range` — `geometry.dim = 4`.
- `02_absorption_efficiency_gt_1` — `sources.beam_0.absorption_efficiency = 1.5`.

Still needed — at least one per class ORNL has seen:
- Missing required state property (e.g. a `solid` state with no `thermal_conductivity_z`). HARD.
- Boundary/material mismatch (radiative BC with no `emissivity` / `radiation_temperature_infty`).
  HARD.
- Mechanical run with no `clamped` boundary. HARD.
- **Explicit time step above the diffusive stability limit** (Group 2 rule A) — the highest-value
  catch, and one the code does **not** make. SOFT/HARD per ORNL's threshold.
- **Under-resolved mesh** for the beam size (Group 2 rule B).
- **Nonphysical material property** / `solidus ≥ liquidus` (Group 2 rule C).
- **Scan path outside the domain** (Group 2 rule E).
- Missing referenced scan-path / mesh file (Group 2 rule F).

Aim for breadth across *categories* over many near-identical variants.
