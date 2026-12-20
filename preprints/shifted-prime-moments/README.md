# [Moments of the shifted prime-divisor functions over Shifted Primes](paper.pdf)

**Yuchen Fan** · 2026

[PDF](paper.pdf) · [LaTeX](paper.tex) · [Original source ZIP](shifted_prime_moment.zip) · [Full Lean verification from Mathlib](ShiftedPrimeMoments_Mathlib_Verified.zip) · [Citation](#citation)

## Citation

[Download BibTeX](https://raw.githubusercontent.com/ankiiatsy/math/main/preprints/shifted-prime-moments/citation.bib)

```bibtex
@misc{Fan:ShiftedPrimeMoments2026,
  author = {Fan, Yuchen},
  title = {{Moments of the shifted prime-divisor functions over Shifted Primes}},
  howpublished = {Preprint, \href{https://github.com/ankiiatsy/math/blob/main/preprints/shifted-prime-moments/paper.pdf}{Fan:ShiftedPrimeMoments2026}},
  year = {2026}
}
```

The link in `howpublished` uses the LaTeX package `hyperref`.

## Statement

Let $\omega_a^*(n)$ count the positive divisors $d$ of $n$ for which $d+a$ is prime. Fix nonzero integers $a,b$ with $a$ even or $b$ odd.

**Theorem 1.** The random variable $W_{a,b}$ in (1.1) is finite almost surely. For every real $s>0$,

$$
M_s(X;a,b)=\frac{1}{\pi(X)}\sum_{\substack{b<r\le X\\r\ \mathrm{prime}}}\omega_a^*(r-b)^s
\sim
\begin{cases}
\mathbb E[W_{a,b}^s], & 0<s<1,\\
\mathfrak S_1(a,b)\log\log X, & s=1,\\
\mathfrak I_s\mathfrak S_s(a,b)(\log X)^{2^s-s-1}, & s>1.
\end{cases}
$$

The constants are finite and strictly positive. Their definitions appear in (1.1)–(1.3) of the [paper](paper.pdf).

**Theorem 2.** For every integer $k\ge 2$, put $q=\operatorname{lcm}(d_1,\ldots,d_k)$. Then

$$
\sum_{\substack{q\le X,\ \gcd(q,b)=1\\ d_i+a\ \mathrm{prime}\ (1\le i\le k)}}\frac{1}{\varphi(q)}
\sim M_k(X;a,b).
$$

The sum runs over ordered tuples of positive integers, with repetitions allowed. Omitting the coprimality condition preserves the leading term if and only if every prime divisor of $b$ divides $a$.

## Lean verification

[Download the complete project](https://github.com/ankiiatsy/math/raw/refs/heads/main/preprints/shifted-prime-moments/ShiftedPrimeMoments_Mathlib_Verified.zip). It uses Lean 4.35.0 and [Mathlib at commit `56a005855ea17e0b0958f73ec801ae140b0a1679`](https://github.com/leanprover-community/mathlib4/tree/56a005855ea17e0b0958f73ec801ae140b0a1679).

In the `ShiftedPrimeMoments` namespace, `theorem_one` and `theorem_two` prove the two main results. The combined declaration is `main_theorems` in `TheoremOne.lean`. The formalization uses integer cutoffs for the moments and also provides `theorem_two_real` for real cutoffs.

With elan and Git installed, run the following commands in the extracted `ShiftedPrimeMoments` directory.

```bash
lake exe cache get
lake build
lake env lean Audit.lean
```

The project README uses the earlier manuscript title, *Real moments of the shifted prime-divisor function over shifted primes*. The two main theorem statements are unchanged.

The archive includes the Lean sources, the pinned dependency manifest, the axiom audit in `Axioms.txt`, and attribution and licensing information in `NOTICE`. The recorded audit for `main_theorems` lists only `propext`, `Classical.choice` and `Quot.sound`.
