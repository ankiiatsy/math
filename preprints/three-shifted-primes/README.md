# [Representing positive rationals by three shifted primes](paper.pdf)

**Yuchen Fan** · 2026

[PDF](paper.pdf) · [LaTeX](paper.tex) · [Original source ZIP](3_prime.zip) · [Full Lean verification from Mathlib](ThreeShiftedPrimes_Mathlib_Verified.zip) · [Citation](#citation)

## Citation

[Download BibTeX](https://raw.githubusercontent.com/ankiiatsy/math/main/preprints/three-shifted-primes/citation.bib)

```bibtex
@misc{Fan:ThreeShiftedPrimes2026,
  author = {Fan, Yuchen},
  title = {{Representing positive rationals by three shifted primes}},
  howpublished = {Preprint, \href{https://github.com/ankiiatsy/math/blob/main/preprints/three-shifted-primes/paper.pdf}{Fan:ThreeShiftedPrimes2026}},
  year = {2026}
}
```

The link in `howpublished` uses the LaTeX package `hyperref`.

## Statement

For every positive rational $s$ and all sufficiently large $X$, the number of ordered prime triples satisfying

$$
X < r \leq 2X, \qquad \frac{(p+1)(q+1)}{r+1}=s
$$

is bounded below by $c_s X/(\log X)^{12/5}$ for some $c_s>0$.

## Lean verification

[Download the complete project](https://github.com/ankiiatsy/math/raw/refs/heads/main/preprints/three-shifted-primes/ThreeShiftedPrimes_Mathlib_Verified.zip). The project uses Lean 4.35.0 and Mathlib 4.35.0. The theorem `Shifted.Paper.positive_rationals` in `MathlibRoute.lean` gives the count above. The theorem `Shifted.Paper.unbounded` gives representations with arbitrarily large $r$.

With elan and Git installed, run these commands inside the extracted project directory.

```bash
sha256sum -c SHA256SUMS
bash verify.sh
```

The archive includes the compilation and kernel replay logs, the axiom audit and the sources used in the formalization. See `PROVENANCE.md` for attribution and licensing.
