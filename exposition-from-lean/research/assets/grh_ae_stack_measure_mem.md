---
type: lemma
title: "Almost-everywhere membership in the floor subgroup for the stack measure"
status: draft
source:
  kind: note
depends_on: [grh_ae_desc_conv_mem, grh_ae_mem_floor_unipotent, grh_ae_floor_measure_mem, grh_measurable_set_floor_group, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_stack_measure, grh_place_2, grh_split_gram, grh_level_2, grh_heisenberg_measure, grh_floor_measure, grh_desc_conv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.ae_stackMeasure_mem"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "173-174"
  statement_hash: "6861cb89341a"
  proof_hash: "7fdb8ee2c1a8"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak{s}`$ be a shape, and let $`T`$ be an $`A`$-valued square matrix indexed by the middle basis indices of $`\mathfrak{s}`$. Let $`m\in\mathbb N`$ and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. For any $`l,i\in\mathbb N`$ and any [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, almost every $`x\in G=U(J_T)`$ with respect to the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{l,i}`$ of $`F`$ belongs to $`H_l`$. Here $`H_l`$ is the subgroup of $`G`$ fixing each basis vector whose floor is strictly less than $`l`$.

Writing $`\eta_a`$ for the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) and $`\theta_a`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`a`$, the stack measure is the descending convolution of the factors $`\eta_a*\theta_a`$ with indices $`a=l+i-1,\ldots,l`$ when $`i>0`$. For $`i=0`$ it is the Dirac measure at the identity.

## Proof

Fix $`F`$ and put $`\sigma_a=\eta_a*\theta_a`$ for each $`a\in\mathbb N`$. By [almost-everywhere membership in the floor unipotent subgroup](grh_ae_mem_floor_unipotent.md), for $`\eta_a`$-almost every $`x`$ we have $`x\in H_a\cap\mathcal N_{< a+1}`$. Membership in this intersection implies membership in $`H_a`$, so $`x\in H_a`$ for $`\eta_a`$-almost every $`x`$. By [almost-everywhere membership in the floor subgroup for the floor measures](grh_ae_floor_measure_mem.md), the same membership holds for $`\theta_a`$-almost every $`x`$.

The given place structure and Hermitian invertibility of $`J_T`$ give s-finiteness of $`\eta_a`$ by [the Bruhat measure and convolution lemmas, part 3](grh_big_cell_measurable_and_conv_sfinite.md). For $`a<\varrho`$, where $`\varrho`$ is the number of hyperbolic pairs, the place Haar measure is $`\sigma`$-finite because $`A`$ is locally compact and Polish. The closed skew subgroup has the same topological properties, so its Haar measure is also $`\sigma`$-finite. Finite coordinate products and the defining pushforward then give s-finiteness of the lower-floor Heisenberg measure. For $`a\ge\varrho`$, the Heisenberg measure is a finite point mass.

Apply [s-finiteness of the floor measures of a level, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md) to $`F`$ with the same place structure and split Gram matrix. For $`a<\varrho`$, weighting the s-finite place volume by the Weyl density and pushing forward gives an s-finite Weyl law. The floor measure $`\theta_a`$ is the convolution of that law with $`\eta_a`$, hence is s-finite by closure under products and pushforwards. At $`a=\varrho`$ and $`a=\varrho+1`$, s-finiteness is part of the level data. At higher floors $`\theta_a`$ is a finite point mass.

The subgroup $`H_a`$ is measurable by the [measurability of the floor subgroup](grh_measurable_set_floor_group.md). Since each input gives almost-everywhere membership in $`H_a`$ and the second input $`\theta_a`$ is s-finite, the product measure gives almost-everywhere membership in $`H_a\times H_a`$. Measurable group multiplication sends $`H_a\times H_a`$ into $`H_a`$, so its pushforward $`\sigma_a`$ gives almost-everywhere membership in $`H_a`$.

Each $`\sigma_a`$ is s-finite because it is the pushforward of the product of the two s-finite measures under group multiplication. A product of two s-finite measures is a countable sum of finite product measures, and pushing this sum forward again gives a countable sum of finite measures. We have therefore verified for every $`a`$ the hypotheses of [almost-everywhere membership in a floor subgroup under descending convolution](grh_ae_desc_conv_mem.md). It gives $`x\in H_l`$ for almost every $`x`$ with respect to the [descending convolution](../definitions/grh_desc_conv.md) $`\sigma_{l+i-1}\ast_m\cdots\ast_m\sigma_l`$, which is $`\mathsf m_{l,i}`$ by definition. When $`i=0`$, the same conclusion follows directly because the measure is the Dirac measure at the identity and $`1\in H_l`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L173-L174)

```lean
lemma ae_stackMeasure_mem : ∀ᵐ x ∂F.stackMeasure l i, x ∈ GT l :=
  ae_descConv_mem (ae_mem_mconv (eventually_and.1 ae_mem_floorUnipotent).1 ae_floorMeasure_mem)
```
