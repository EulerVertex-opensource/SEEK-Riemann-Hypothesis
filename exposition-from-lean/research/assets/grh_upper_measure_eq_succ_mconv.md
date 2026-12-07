---
type: lemma
title: "Successor convolution identity for upper measures"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_upper_measure, grh_floor_measure, grh_desc_conv, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.upperMeasure_eq_succ_mconv"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "133-134"
  statement_hash: "4b008aba6274"
  proof_hash: "1dd1cd8c8f62"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index type and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index type, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$, and let $`m\in\mathbb N`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible. Write $`G`$ for the unitary group of $`J_T`$, equipped with the measurable structure induced by the matrix coordinates.

For each $`l\in\mathbb N`$ and each [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, write $`\theta_j`$ for the [floor measures](../definitions/grh_floor_measure.md) of $`F`$ on $`G`$. These are the convolution $`\omega_j\ast_m\eta_j`$ of the [Weyl law](../definitions/grh_weyl_law.md) $`\omega_j`$ and the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_j`$ for $`j<\varrho`$, the measure $`\theta`$ of $`F`$ for $`j=\varrho`$, the measure $`\mu_H`$ of $`F`$ for $`j=\varrho+1`$, and the Dirac measure $`\delta_1`$ at the group identity for $`j\ge\varrho+2`$. The [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge l}`$ is the [descending convolution](../definitions/grh_desc_conv.md) of the $`\max(\varrho+2-l,0)`$ consecutive floor measures starting at index $`l`$, with the highest index on the left and the empty convolution equal to $`\delta_1`$. Then, as measures on $`G`$,

```math
\theta_{\ge l}=\theta_{\ge l+1}\ast_m \theta_l,
```

where $`\ast_m`$ denotes multiplicative convolution.

## Proof

Fix $`l`$ and $`F`$, put $`N=\varrho+2`$, and write $`C(a,k)=\theta_{a+k-1}\ast_m\cdots\ast_m\theta_a`$ for the descending convolution of $`k`$ consecutive floor measures starting at $`a`$. Its defining equations are

```math
C(a,0)=\delta_1,\qquad C(a,k+1)=C(a+1,k)\ast_m\theta_a.
```

If $`l< N`$, then $`l+1\le N`$, so $`N-l=(N-(l+1))+1`$ in natural-number arithmetic. Applying the successor equation gives

```math
\theta_{\ge l}=C(l,N-l)=C(l+1,N-(l+1))\ast_m\theta_l=\theta_{\ge l+1}\ast_m \theta_l.
```

If $`l\ge N`$, both natural-number differences $`N-l`$ and $`N-(l+1)`$ truncate to zero. Thus both upper measures are $`\delta_1`$ by the zero-length equation. Since $`l\ge\varrho+2`$, the last case of the definition of the floor measures also gives $`\theta_l=\delta_1`$. The right-hand side is therefore $`\delta_1\ast_m\delta_1=\delta_1`$, which equals the left-hand side.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L133-L134)

```lean
lemma upperMeasure_eq_succ_mconv : F.upperMeasure l = F.upperMeasure (l + 1) ∗ₘ F.floorMeasure
  l := by grind [descConv.eq_def, floorMeasure, mconv_dirac_one]
```
