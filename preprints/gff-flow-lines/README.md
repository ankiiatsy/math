# [Constructing flow lines of the Gaussian free field via mollification](paper.pdf)

**Yuchen Fan and Zhenfeng Tu** · 2026

[PDF](paper.pdf) · [LaTeX](paper.tex) · [Original source ZIP](ldp_flow_line_updated.zip) · [Full Lean verification from Mathlib](GFF-Flow-Lines-Lean.zip) · [Citation](#citation)

## Citation

[Download BibTeX](https://raw.githubusercontent.com/ankiiatsy/math/main/preprints/gff-flow-lines/citation.bib)

```bibtex
@misc{FanTu:GFFFlowLines2026,
  author = {Fan, Yuchen and Tu, Zhenfeng},
  title = {{Constructing flow lines of the Gaussian free field via mollification}},
  howpublished = {Preprint, \href{https://github.com/ankiiatsy/math/blob/main/preprints/gff-flow-lines/paper.pdf}{FanTu:GFFFlowLines2026}},
  year = {2026}
}
```

The link in `howpublished` uses the LaTeX package `hyperref`.

## Statement

Let $0<\kappa<4$ and let $h$ be a Gaussian free field on the upper half-plane with the boundary values in Section 1.2 of the [paper](paper.pdf). Fix an initial direction $\theta\in(0,\pi)$. Let $\eta^\varepsilon$ be the trajectory of the mollified field and $\eta$ the imaginary geometry flow line of angle $\theta-\pi/2$. Write $U^\varepsilon$ and $U$ for their Loewner driving functions.

**Theorem 2.** Almost surely, the smooth trajectories are proper simple chords of infinite capacity for every $\varepsilon>0$, and for every finite $T$,

$$
\lim_{\varepsilon\downarrow0}\left(
\sup_{0\le t\le T}|\eta^\varepsilon(t)-\eta(t)|
+\sup_{0\le t\le T}|U^\varepsilon_t-U_t|
\right)=0.
$$

The paper also proves geometric confinement, convergence for a class of boundary data that agree near the origin, and stability under small smooth perturbations supported in a fixed compact subset of the upper half-plane.

To compile the manuscript, keep [Backtracking-Inner.pdf](Backtracking-Inner.pdf) beside [paper.tex](paper.tex), or extract the [original source ZIP](ldp_flow_line_updated.zip) and compile `main.tex`.

## Lean verification

[Download the complete project](https://github.com/ankiiatsy/math/raw/refs/heads/main/preprints/gff-flow-lines/GFF-Flow-Lines-Lean.zip). It uses Lean 4.24.0 and [Mathlib at commit `f897ebcf72cd16f89ab4577d0c826cd14afaafc7`](https://github.com/leanprover-community/mathlib4/commit/f897ebcf72cd16f89ab4577d0c826cd14afaafc7).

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

With elan and Git installed, run the following commands in the extracted directory containing `lakefile.toml`.

```bash
sha256sum -c SHA256SUMS
lake exe cache get
lake build
lake env lean -j2 -s131072 --run verification/CheckKernel.lean
```

The recorded build covers 788 proof modules. Independent kernel replay checked all 29,583 theorem constants. The audit found only `propext`, `Classical.choice` and `Quot.sound`. See `verification/RevisionAudit.log` and `verification/replay.log`.

## Acknowledgements

The archive includes `ACKNOWLEDGEMENTS.md`, `THIRD-PARTY.md`, `UPSTREAM.tsv` and the corresponding license notices. These document the contributions of Leonardo Bonanno and collaborators, Rémy Degenne, David Ledvinka, Raphael Coelho, R. Kirov and the Lean and Mathlib communities.

**Lean archive SHA-256**

```text
8b5b396f99c0e2253cfe5fb7042bab8f82b367570e922f3888e847b75631f770
```
