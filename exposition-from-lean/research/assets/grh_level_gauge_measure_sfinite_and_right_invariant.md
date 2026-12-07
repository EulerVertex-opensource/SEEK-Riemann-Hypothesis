---
type: lemma
title: "S-finiteness of the floor measures of a level"
status: draft
source:
  kind: note
depends_on: [grh_is_mul_right_invariant_group_measure, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_weyl_law, grh_floor_weyl, grh_heisenberg_measure, grh_group_measure]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Level.instSFiniteSubtypeGeneralLinearGroupBesselIndexMemSubgroupGFloorMeasure"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "49-49"
---

## Statement

**Setting.** Let $`A`$ be a commutative ring with involution, topology, measure-space structure, and [place structure](../definitions/grh_place_2.md). Fix a shape $`(\varrho,\kappa,k_0)`$ and a middle matrix $`T`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Let $`G=U(J_T)`$, and let $`F`$ be a [level](../definitions/grh_level_2.md) for a finite orthonormal index set $`\iota`$, the matrix $`T`$, and $`m\in\mathbb N`$. Denote the two measures supplied by $`F`$ by $`\theta`$ and $`\mu_H`$.

1. For every $`l\in\mathbb N`$, the [floor measure](../definitions/grh_floor_measure.md) $`\theta_l`$ on $`G`$ is s-finite, i.e., a countable sum of finite measures. Its four branches are

   $`\displaystyle \theta_l= \begin{cases} \omega_l*\eta_l & l<\varrho,\\ \theta & l=\varrho,\\ \mu_H & l=\varrho+1,\\ \delta_{1_G} & l>\varrho+1. \end{cases}`$

   Here $`*`$ is convolution in the indicated order. On the first branch the [Weyl law](../definitions/grh_weyl_law.md) $`\omega_l`$ is the image under $`c\mapsto w_l(c)^{-1}`$ of the place volume weighted by $`\mathrm{mod}_A(c)^{|\kappa|+1+2(\varrho-l-1)}`$, where $`w_l(c)`$ is the [single-floor Weyl element](../definitions/grh_floor_weyl.md) and $`\mathrm{mod}_A`$ is the place modulus. The [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_l`$ is the image of product volume on the next floor's coordinate space and the skew-adjoint scalars under the Heisenberg element map.

For the full [group measure](../definitions/grh_group_measure.md), use [right invariance of the full stack of floors](grh_is_mul_right_invariant_group_measure.md).

## Proof

1. Split according to the four branches. For $`l<\varrho`$, the volume on $`A`$ is s-finite, and weighting an s-finite measure by a density and pushing it forward preserve s-finiteness. Thus $`\omega_l`$ is s-finite. The Heisenberg measure is s-finite by part 3 of [the Bruhat measure and convolution lemmas](grh_big_cell_measurable_and_conv_sfinite.md). Their convolution is the image of their s-finite product measure under multiplication. For $`l=\varrho`$ and $`l=\varrho+1`$, s-finiteness of $`\theta`$ and of $`\mu_H`$ is part of the level datum. At every higher floor the point mass at $`1_G`$ is finite.

## Formalization

[Pinned Lean source, line 49](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L49-L49)

```lean
instance : SFinite (F.floorMeasure l) := by fun_cases floorMeasure <;> infer_instance
```
