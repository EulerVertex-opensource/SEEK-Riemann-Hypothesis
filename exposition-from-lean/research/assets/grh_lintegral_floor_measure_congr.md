---
type: lemma
title: "Equality of lower Lebesgue integrals from agreement on the floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_ae_floor_measure_mem]
uses_definitions: [grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.lintegral_floorMeasure_congr"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "127-129"
  statement_hash: "cd69af01d88a"
  proof_hash: "179a68823a10"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a choice of [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Let $`m\in\mathbb N`$ and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for its unitary group with its measurable structure, and let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md).

Let $`l\in\mathbb N`$ and write $`H_l`$ for the subgroup of $`G`$ whose elements fix each basis vector whose floor is strictly less than $`l`$. The floor is $`a`$ for $`e_{a+1}`$ and $`e^*_{a+1}`$ with $`0\le a<\varrho`$, $`\varrho`$ for $`z`$, and $`\varrho+1`$ for each basis vector indexed by $`\kappa`$. Let $`\theta_l`$ be the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`l`$, a measure on $`G`$. Let $`f,\Phi\colon G\to[0,\infty]`$ be arbitrary functions and let $`\mu`$ be a measure on $`G`$. Suppose $`\theta_l=\mu`$ and that for every $`\sigma\in G`$, membership $`\sigma\in H_l`$ implies $`f(\sigma)=\Phi(\sigma)`$. Then the lower Lebesgue integrals satisfy

```math
\int_G^- f(\sigma)\,d\theta_l(\sigma)=\int_G^- \Phi(\sigma)\,d\mu(\sigma).
```

## Proof

By [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), $`\sigma\in H_l`$ for $`\theta_l`$-almost every $`\sigma\in G`$. At every such point the assumed equality on $`H_l`$ gives $`f(\sigma)=\Phi(\sigma)`$. Apply the agreement of lower Lebesgue integrals under conditional almost-everywhere equality with measure $`\theta_l`$ and condition $`\sigma\in H_l`$ to obtain

```math
\int_G^- f(\sigma)\,d\theta_l(\sigma)=\int_G^- \Phi(\sigma)\,d\theta_l(\sigma).
```

Substituting $`\mu`$ for $`\theta_l`$ on the right using the given equality of measures yields the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L127-L129)

```lean
@[congr] lemma lintegral_floorMeasure_congr {μ} (e : F.floorMeasure l = μ) (h : ∀ σ ∈ GT l, f σ =
  Φ σ) : lintegral (F.floorMeasure l) f = lintegral μ Φ :=
  e ▸ lintegral_congr_of_ae_imp ae_floorMeasure_mem h
```
