---
type: definition
title: "Norm-weighted product of squared partial Hecke L-values"
status: draft
depends_on: [grh_aut_char, grh_aut_char_l]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lValueProd"
  module: "Lib.SiegelWeil.Tower.LargeSideConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean"
  lines: "24-25"
  statement_hash: "bbd2942bfb83"
  proof_hash: "d37ccf0bf257"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`S`$ be any subset of its finite places, let $`\nu\in\widehat{[U(1)]}`$ be a [continuous circle-valued character of the norm-one adeles](grh_aut_char.md) of $`E`$ that is trivial on the diagonally embedded norm-one elements of $`E`$, and let $`e\in\mathbb N`$. For a finite place $`w`$, write $`q_w=\#(\mathcal O_E/w)`$ for its residue field cardinality. We write $`\mathcal L(S,\nu,e)`$ for the real number

```math
\mathcal L(S,\nu,e)=P(S)^{e^2}\prod_{z=1}^{e}\lvert L^S(\nu,z)\rvert^2,
\qquad
P(S)=\begin{cases}
\displaystyle\prod_{w\in S}q_w,&S\text{ finite},\\
1,&S\text{ infinite}.
\end{cases}
```

Here $`P(S)`$ is formed in $`\mathbb N`$ and viewed as a real number in the formula. The finite-support product returns $`1`$ on infinite multiplicative support, which occurs when $`S`$ is infinite because every $`q_w>1`$. Empty products equal $`1`$, so the value at $`e=0`$ is $`1`$. The second product ranges over natural numbers $`1\le z\le e`$, with each $`z`$ viewed as a real argument, and $`\lvert\cdot\rvert`$ is complex modulus.

The function $`L^S(\nu,\cdot)`$ is the [partial Hecke](grh_aut_char_l.md) $`L`$-function of the idele character $`x\mapsto\nu(x/\bar x)`$, with the Euler factors at $`S\cup\bar S`$ omitted, where $`\bar S`$ is the set of conjugate places. More precisely, set $`a_w=0`$ on $`S\cup\bar S`$. At every other finite place, let $`a_w`$ be the value of that Hecke character on the idele with the chosen local uniformizer at $`w`$ and $`1`$ at every other place. The definition uses the extension by continuity from $`(1,\infty)`$ of

```math
s\longmapsto\exp\!\left(-\sum_w\log(1-a_wq_w^{-s})\right),
```

where the sum is over all finite places, the logarithm and power are complex, and the sum is the totalized sum, which is $`0`$ for a nonsummable family. At $`s=1`$ the extension uses the right-hand limit when it exists and an arbitrary fixed value otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean#L24-L25)

```lean
/-- The number (∏_{w ∈ S} Nw)^(e²) · ∏_{z=1}^{e} |L^S(z, ν)|², for a natural number e. -/
noncomputable def lValueProd S (ν : AutChar E) (e : ℕ) :=
  (∏ᶠ w ∈ S, FinPlace.q w : ℕ) ^ e ^ 2 * ∏ z ∈ .Icc 1 e, ‖ν.L S z‖ ^ 2
```
