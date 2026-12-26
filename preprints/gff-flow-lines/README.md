# Constructing flow lines of the Gaussian free field via mollification

**Yuchen Fan and Zhenfeng Tu** · Lean formalization · December 26, 2026

[Download the Lean project](https://raw.githubusercontent.com/ankiiatsy/math/main/preprints/gff-flow-lines/GFF-Flow-Lines-Lean.zip) · [View the archive on GitHub](GFF-Flow-Lines-Lean.zip) · [Pinned Mathlib revision](https://github.com/leanprover-community/mathlib4/commit/f897ebcf72cd16f89ab4577d0c826cd14afaafc7)

For each fixed initial direction in $(0,\pi)$ and $0<\kappa<4$, the mollified trajectories and their driving functions converge almost surely, locally uniformly in capacity time. The formalization also covers geometric confinement, boundary data that agree near the origin, and stability under smooth interior perturbations.

## Reading the proof

The archive contains the source, build configuration and verification records. Start with `RevisedResults.lean` and the theorem `Chordal.AllRadii.Stability.Angles.revised_results`.

| Result | File in the archive |
| --- | --- |
| Geometric confinement and the two auxiliary lines | `TiltGraph.lean`, `PairedLines.lean` |
| Almost sure convergence for a fixed initial direction | `CommonDirection.lean` |
| General boundary conditions away from the origin | `AngleBoundary.lean` |
| Stability and uniform spherical convergence | `SphereLimits.lean`, `RevisedResults.lean` |
| Spatial tail bound | `SpatialTightness.lean` |
| Counterexample for a boundary step at the origin | `AngleObstruction.lean` |

`DRAFT-GUIDE.md` relates the manuscript to the formal statements. Some intermediate estimates are proved by a different route. See `verification/Statements.txt` for the exact hypotheses and conclusions.

## Reproducing the checks

Extract the ZIP and run the following commands from the directory containing `lakefile.toml`. The project pins Lean 4.24.0 and uses Mathlib as its only direct Lake dependency.

```sh
lake exe cache get
lake build
lake env lean -j2 -s131072 --run verification/CheckKernel.lean
```

The recorded build covers 788 proof modules. Independent kernel replay checked all 29,583 theorem constants. The audit found only `propext`, `Classical.choice` and `Quot.sound`. See `verification/RevisionAudit.log` and `verification/replay.log`.

## Acknowledgements

The archive includes `ACKNOWLEDGEMENTS.md`, `THIRD-PARTY.md`, `UPSTREAM.tsv` and the corresponding license notices. These document the contributions of Leonardo Bonanno and collaborators, Rémy Degenne, David Ledvinka, Raphael Coelho, R. Kirov and the Lean and Mathlib communities.

**Archive SHA-256**

```text
8b5b396f99c0e2253cfe5fb7042bab8f82b367570e922f3888e847b75631f770
```
