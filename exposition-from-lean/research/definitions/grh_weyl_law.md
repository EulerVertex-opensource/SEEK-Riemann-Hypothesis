---
type: definition
title: "Weighted Pushforward Measure of the Inverse Weyl Element"
status: draft
depends_on: [grh_shape_k, grh_floor_weyl, grh_place_2, grh_shape_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.weylLaw"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "248-249"
  statement_hash: "9027bfe5cbd6"
  proof_hash: "2bb5b70a386b"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`c\mapsto\bar c`$, equipped with a topology, a measure space structure with volume $`dc`$, and a [place structure](grh_place_2.md). Use the additive Haar volume $`dc`$ and the place modulus $`\mathrm{mod}_A\colon A\to[0,\infty]`$, which is a measurable multiplicative monoid homomorphism. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. The full basis consists of this middle block and the hyperbolic pairs $`(e_j,e_j^*)`$ for $`1\le j\le\varrho`$. Write $`J_T`$ for the [split Gram matrix](grh_split_gram.md) with middle block $`T`$ and hyperbolic blocks pairing $`e_j`$ with $`e_j^*`$ by the identity. Let $`U(J_T)`$ be the group of invertible matrices on this basis satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ denotes conjugate transpose.

For each $`l\in\mathbb N`$, put

```math
d_l=|\kappa|+1+2\max\{\varrho-(l+1),0\}.
```

For $`c\in A`$, let $`s_l(c)\in U(J_T)`$ be the [Weyl element at floor](grh_floor_weyl.md) $`l`$. If $`l<\varrho`$ and $`c`$ is a unit, it sends $`e_{l+1}`$ to $`c e_{l+1}^*`$ and $`e_{l+1}^*`$ to $`(\bar c)^{-1}e_{l+1}`$ and fixes every other basis vector. If $`l\ge\varrho`$ or $`c`$ is a nonunit, it is the identity.

Let $`\mu_l`$ be the measure on all of $`A`$ with density $`\mathrm{mod}_A(c)^{d_l}`$ with respect to $`dc`$, using the natural-number power in $`[0,\infty]`$. Thus for every measurable $`B\subseteq A`$,

```math
\mu_l(B)=\int_B \mathrm{mod}_A(c)^{d_l}\,dc.
```

With $`f_l(c)=s_l(c)^{-1}`$, we write $`\omega_l`$ for the pushforward measure $`(f_l)_*\mu_l`$ on $`U(J_T)`$. When $`f_l`$ is $`\mu_l`$-almost everywhere measurable, its value on a measurable set $`Y\subseteq U(J_T)`$ is $`\mu_l(f_l^{-1}(Y))`$. Otherwise the pushforward is, by convention, the zero measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L248-L249)

```lean
/-- The law of w_l(c)⁻¹, w_l(c) the Weyl element of floor l, when c in A has the measure
md(c)^{d_l} dc, d_l = |κ| + 1 + 2(ϱ − l − 1). -/
abbrev Place.weylLaw (l : ℕ) : Measure T.G :=
  (volume.withDensity (md · ^ (𝔰.k + 1 + 2 * (𝔰.ϱ - (l + 1))))).map fun c ↦ (floorWeyl l c)⁻¹
```
