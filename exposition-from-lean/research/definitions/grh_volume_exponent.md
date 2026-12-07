---
type: definition
title: "Volume exponent of a level"
status: draft
depends_on: [grh_level_2, grh_shape_n, grh_place_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.volumeExponent"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "81-81"
  statement_hash: "c873a0443f56"
  proof_hash: "c07f8426f0da"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, where $`z`$ is the extra index. Take $`m\in\mathbb N`$. Assume that the [split Gram matrix](grh_split_gram.md) $`J_T`$, the Gram matrix obtained by adjoining $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible.

For a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, we write $`s_F`$ for its volume exponent, defined by
```math
s_F=\max\bigl\{0,\,|\iota|-(3(\varrho+1)+1+m)\bigr\}\in\mathbb N,
```
where the difference inside the maximum is taken in $`\mathbb Z`$. For fixed parameters the value is independent of the data of $`F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L81-L81)

```lean
/-- The exponent s = |ι| − (3(ϱ+1) + 1 + m), truncated at zero, of the volumes in the weight
`Level.floorWeight`. -/
abbrev volumeExponent (_ : Level ι T m) := card ι - (3 * 𝔰.n + 1 + m)
```
