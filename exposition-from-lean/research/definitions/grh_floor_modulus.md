---
type: definition
title: "Floor modulus of a unit"
status: draft
depends_on: [grh_shape_k, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.floorModulus"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "89-89"
  statement_hash: "e2be49c438cb"
  proof_hash: "5eb5c2a726fd"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Write $`\mathrm{mod}_A\colon A\to[0,\infty]`$ for the multiplicative modulus of $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic planes and a finite index set $`\kappa`$ with distinguished index $`k_0`$, and put $`k=|\kappa|`$. Let $`T`$ be a matrix over $`A`$ indexed in both directions by $`\kappa\sqcup\{z\}`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible. Fix $`m\in\mathbb N`$ and a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$.

For every $`l\in\mathbb N`$ and every unit $`g\in A^\times`$, we write $`\mathrm{mod}^{(l)}(g)`$ for the floor modulus in $`[0,\infty]`$, defined by

```math
\mathrm{mod}^{(l)}(g)
=\mathrm{mod}_A(g)^{\,k+1+2\max\{\varrho-(l+1),0\}}\cdot\mathrm{mod}_A(g)^{1/2}.
```

Here $`\mathrm{mod}_A(g)`$ means evaluation on $`g`$ as an element of $`A`$. The first factor uses a natural-number power with truncated subtraction, and the second uses the extended nonnegative real power with real exponent $`1/2`$. The natural-number exponent is $`k-1+2(\varrho-l)`$ for $`l<\varrho`$ and $`k+1`$ for $`l\ge\varrho`$. If $`g`$ is omitted, it defaults to the distinguished Hermitian unit of $`F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L89-L89)

```lean
/-- For a unit g, by default that of the level, the number md(g)^{d+1/2}, where d = |κ| − 1 +
2(ϱ − l) if l < ϱ and d = |κ| + 1 otherwise. -/
def floorModulus l (g := F.g) := P.md g ^ (𝔰.k + 1 + 2 * (𝔰.ϱ - (l + 1))) * P.md g ^ (2⁻¹ : ℝ)
```
