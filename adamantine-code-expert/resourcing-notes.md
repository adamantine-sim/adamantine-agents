# Resourcing notes — adamantine

How a run launches, when it wants a GPU, and how big it should be — the engineering judgment
that decides the hardware a run gets. Rescale maps this to the exact version and core-type
codes; the lab provides the *how it launches, when, and how big*.

> **Status: run command + CPU/GPU grounded from official docs/repo; sizing and walltime are LAB
> TODO** — the public docs give the launch mechanics but no core-count or walltime guidance.
> Correct anything below that does not match how ORNL actually runs adamantine.

## Run command

adamantine takes a single input file via the `--input-file` (`-i`) flag. The input file is a
Boost property-tree file in INFO format (`.info`); a `.json` extension is parsed as JSON instead.

Serial:

```
./adamantine --input-file=input.info
```

MPI (distributed memory, via deal.II/MPI) — this is the normal way to run:

```
mpirun -n <N> ./adamantine --input-file=input.info
```

The official quickstart runs its small demo with `mpirun -n 2`. Multithreading has a known bug
and should be disabled by exporting `DEAL_II_NUM_THREADS=1` before the run.

- LAB TODO: confirm which adamantine version/build ORNL will run (the vendored golden deck in
  `grounding/` is from the repo's `master`; the official quickstart demo decks are `release/1.1`).
  Key names and enums are version-specific, so the version the generator targets must be known.

## CPU vs. GPU

- **CPU (`memory_space host`) is the default** and is what the input schema falls back to when
  `memory_space` is unset.
- **GPU (`memory_space device`)** runs the thermal operator on the device and requires that
  adamantine (via Kokkos) was built with GPU support. It is set with the top-level
  `memory_space device` key in the input file.
- adamantine is built on deal.II / Kokkos / Trilinos / ArborX; GPU acceleration is through
  Kokkos device kernels.
- LAB TODO: when does a problem class actually warrant the GPU build over CPU (problem size,
  3D vs. 2D, mesh/DoF count, mechanical vs. thermal-only)? The docs state the capability exists
  but give no crossover guidance.

## Sizing

- The official quickstart demo is a small 2D thermal case run on `mpirun -n 2`.
- LAB TODO (not in the public docs): rough core counts for a representative ORNL run; when a
  case wants to scale up; single-node vs. multi-node. Note from the changelog: MPI for
  (thermo-)mechanical runs is supported **only without adaptive mesh refinement** — relevant when
  sizing a mechanical job.

## Cost / walltime

- LAB TODO (not in the public docs): expected walltime for a representative run and any cost
  sensitivity, to set engineer expectations. The quickstart demo is deliberately tiny and is not
  a sizing reference.
