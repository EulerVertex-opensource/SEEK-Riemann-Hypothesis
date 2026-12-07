---
type: definition
title: "Global Constant of a Gauge"
status: draft
depends_on: [grh_shape_n, grh_place_2, grh_split_gram, grh_level_2, grh_gauge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.globalConst"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "93-93"
  statement_hash: "1022e56d45ca"
  proof_hash: "22ab9f8d9443"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](grh_place_2.md) $`P`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`\iota`$ be a finite set and let $`m\in\mathbb N`$.

Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$, where $`\{\ast\}`$ is a singleton. Assume that its [split Gram matrix](grh_split_gram.md) $`J_T`$ is Hermitian and invertible. The split Gram matrix has $`T`$ as its middle block and identity matrices pairing the two outer blocks of size $`\varrho`$, with all other blocks zero.

For a [level](grh_level_2.md) $`F`$ for $`(\iota,T,m)`$ and a [gauge](grh_gauge.md) $`\Gamma`$ of $`F`$, write $`\Lambda_\Gamma\in[0,\infty]`$ for the number $`\Lambda`$ that is part of $`\Gamma`$. The gauge axioms give $`2\le\Lambda_\Gamma<\infty`$. With $`n=\varrho+1`$ the [number of vectors in the frame](grh_shape_n.md), we write $`C_\Gamma\in[0,\infty]`$ for the global constant:

```math
C_\Gamma=\Lambda_\Gamma^{\,10^6 n^3}=\Lambda_\Gamma^{\,10^6(\varrho+1)^3}.
```

The power uses a natural-number exponent. When $`\varrho=0`$, the exponent is $`10^6`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/WeightPlancherel.lean#L93-L93)

```lean
/-- The constant Λ^{10⁶(ϱ+1)³} of a gauge. -/
noncomputable abbrev Gauge.globalConst := Γ.Λ ^ (10 ^ 6 * 𝔰.n ^ 3)
```
