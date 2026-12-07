---
type: lemma
title: "The gauge parameter is at least one"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gauge, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.one_le_Lambda"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "303-304"
  statement_hash: "c1e9d0caafb5"
  proof_hash: "3742c281fead"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be a square matrix over $`A`$ indexed by the disjoint union of $`\kappa`$ and a singleton. Let $`m\in\mathbb N`$ and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible. For every [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$ and every [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$, the gauge parameter $`\Lambda(\Gamma)`$ satisfies

```math
1\le \Lambda(\Gamma)
```

in the extended nonnegative real numbers.

## Proof

The first of the numerical bounds required in the definition of a gauge gives $`2\le\Lambda(\Gamma)`$. In the extended nonnegative reals, $`1\le 2`$. Transitivity gives $`1\le\Lambda(\Gamma)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L303-L304)

```lean
@[simp] lemma Gauge.one_le_Lambda (Γ : Gauge F) : 1 ≤ Γ.Λ :=
  one_le_two.trans Γ.two_le_and_pairs_le.1
```
