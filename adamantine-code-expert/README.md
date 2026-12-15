# adamantine code-expert bundle

An input-writing agent bundle for [`adamantine`](https://github.com/adamantine-sim/adamantine), an
open-source thermomechanical finite-element code for additive manufacturing (deal.II / Kokkos /
Trilinos / ArborX). It targets Adamantine 1.1 and writes JSON inputs; it does not run jobs.

> The agent writes Adamantine input files. The user supplies the scan-path file; the agent only
> references its filename and format. Read `GAP-LIST.md` for the
> remaining project-specific inputs this draft needs to avoid guessing.

## Layout

```
adamantine/
├── README.md                       ← you are here
├── GAP-LIST.md                     ← project inputs the agent must request when missing
├── AGENT-DEFINITION.md             ← role, scope, grounding priority, behavior → agent system prompt
├── resourcing-notes.md             ← scope note; execution advice is outside this agent
├── skills/
│   ├── adamantine-input-generator/ ← build a 1.1 JSON input using release examples and schema
│   └── adamantine-input-validator/ ← catch bad inputs before submission (+ flawed-decks test set)
└── grounding/
    └── golden-decks/                     ← 5 development-snapshot layout examples; check against 1.1
                                             thermal_2d_basic, thermal_3d_deposition,
                                             thermomechanical_3d, electron_beam_2d_units,
                                             five_axis_3d
```

## How this bundle is grounded

The input writer follows the Adamantine **1.1 release schema and examples**. It uses MIST as the
preferred source for material records and the Adamantine Utils Python validator for JSON structure
when that utility is available.

The five local decks came from development `master`; they are layout references, not certified 1.1
templates. The generator points to 1.1 release examples and rejects unsupported newer keys. Material
data comes from MIST, with provenance retained and missing required fields requested. The Python JSON
validator checks structural rules, not material-property functions or physical stability. Its
current `main` version accepts some features newer than 1.1, so the 1.1 schema remains authoritative.

The agent does not launch jobs. Execution and resourcing are outside its scope.
