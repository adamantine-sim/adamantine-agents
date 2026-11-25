# adamantine bundle — gap list (grounded vs. lab TODO)

How far the official material alone gets this bundle, section by section: what can be filled
directly from the public docs/repo, and what still needs ORNL input.

**Headline:** the *structure, schema, input mechanics, and the entire code-enforced validation
rule set* came straight from the official material — that's most of the scaffolding. What the
official material **cannot** give is the *numbers and physics judgment*: alloy properties,
stability/resolution thresholds, and hardware sizing. (Golden decks turned out to be mostly
grounded too — the docs ship worked examples, so three are vendored.) The numbers and physics
judgment are the real ORNL deliverables, and they're exactly the parts that make the agent
trustworthy rather than merely well-formed.

Grounding tags: **[Grounded]** = taken directly from docs/repo. **[Partial]** = scaffold grounded,
key values are TODO. **[Lab TODO]** = needs ORNL input the sources don't carry.

---

## AGENT-DEFINITION.md — [Grounded], one [Lab TODO]
- **Grounded:** role, domain (AM thermomechanical), in/out-of-scope physics (thermal / mechanical
  / coupled, data assimilation, ensemble), grounding priority, behavior rules. All supported by
  the docs home + README.
- **Lab TODO:** which advanced capabilities (data assimilation, ensemble, microstructure export)
  are in scope vs. deferred.

## resourcing-notes.md — [Partial]
- **Grounded:** run command (`./adamantine --input-file=…`), MPI form (`mpirun -n N`), the
  `DEAL_II_NUM_THREADS=1` multithreading workaround, and CPU-vs-GPU selection
  (`memory_space host|device`, Kokkos). All from the docs run/quickstart pages and the input
  schema.
- **Lab TODO:** core counts for a representative run, single- vs. multi-node guidance, the
  CPU→GPU crossover criterion, and expected walltime / cost. **The public docs give none of
  this** — the quickstart's `-n 2` is a toy. This is the single biggest resourcing gap.

## skills/adamantine-input-generator/ — [Grounded] scaffold + golden decks, [Lab TODO] knobs
- **Grounded:** the full workflow (golden-deck-first, required inspection, determine-the-run
  categories, SI-unit conventions, execution-targets-Rescale), and the parameter checklist —
  every input section, key, unit, enum, and default is transcribed from the input-file reference
  and the source schema, with version annotations (1.1+/1.2+). Five golden decks are vendored
  (2D thermal, 3D thermal + deposition, 3D thermo-mechanical, 2D electron-beam + units, 3D
  event-series five-axis) from the repo's documented examples / test decks.
- **Lab TODO:** golden decks for the cases not yet covered (imported mesh, data assimilation /
  ensemble — the docs have examples, see grounding); the per-case "what must change when the
  alloy/beam/dimension differs" manifest; which parameters are the real DOE sweep knobs; vetted
  alloy property values.

## skills/adamantine-input-validator/ — [Grounded] for structural rules, [Lab TODO] for physics
- **Grounded (high confidence):** **Group 1** of `validation-rules.md` — 19 structural/enum/
  required-field rules — is transcribed verbatim from adamantine's own `validate_input_database`.
  This is the strongest-grounded part of the whole bundle: it's the code's own contract.
- **Key finding:** adamantine runs this validator itself at startup and aborts on these errors.
  So Group 1's value is *failing fast before submission*, not uniqueness. **The code checks no
  physics, stability, or resolution** — that gap (Group 2) is where the lab's validator earns its
  keep.
- **Lab TODO:** **Group 2** — the explicit-time-step diffusive-stability limit (constant C),
  mesh-resolution-vs-melt-pool threshold, per-alloy property plausibility ranges, and power bands.
  These prevent wasted compute and are pure domain knowledge; the docs give no numbers.

## skills/adamantine-input-validator/flawed-decks/ — [Partial]
- **Grounded / seeded:** two complete flawed decks (`dim=4`; `absorption_efficiency=1.5`), both
  tied to code asserts, with `expected.md`. Enough to exercise the validator end-to-end.
- **Lab TODO:** the rest of the test set — especially the Group-2 physics/stability faults — must
  be authored by ORNL to measure the 90%+ catch target against real failure modes.

## grounding/ — [Grounded] for core cases, [Lab TODO] for the rest
- **Grounded / vendored:** five known-good golden decks with provenance and version caveats —
  `thermal_2d_basic/` (`applications/input.info`), `thermal_3d_deposition/` (the documented
  "Thermal Simulation" example, `demo_316_short.info`), `thermomechanical_3d/`
  (`thermoelastic_bare_plate.info`), `electron_beam_2d_units/` (`integration_2d_units.info`), and
  `five_axis_3d/` (`five_axis.info`); pointers to the docs, repo schema, tutorials, and the other
  documented `tests/data/` examples (data assimilation, AMR, anisotropic, imported mesh).
- **Lab TODO:** golden decks for cases still uncovered (imported mesh, data assimilation — the
  docs have examples), vetted alloy property sets, and any internal manuals/papers.

---

## Bottom line
- **Filled directly from official material:** bundle structure; agent scope & grounding; the full
  input schema and parameter checklist; the launch mechanics and CPU/GPU selection; the entire
  code-enforced validation rule set (19 rules); five vendored golden decks (2D thermal,
  3D thermal + deposition, 3D thermo-mechanical, 2D electron-beam + units, 3D event-series
  five-axis); two seed flawed decks.
- **Still needs ORNL:** hardware sizing & walltime; the physics/stability/resolution validation
  thresholds; vetted alloy properties; golden decks for cases still uncovered (electron beam,
  imported mesh, data assimilation); the rest of the flawed-deck test set; and confirmation of
  the deployed adamantine version (which governs whether the vendored schema/decks are correct).
- **In one line:** the official docs/repo get you a complete,
  correctly-shaped skeleton and an unusually strong *structural* validator for free — but roughly
  everything that encodes **physical judgment and hardware reality** still needs the lab.
