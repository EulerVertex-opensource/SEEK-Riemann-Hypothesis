---
type: lemma
title: "A nonzero pivot modulus gives a nonzero kernel value on the floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_exists_ne_zero_of_ae, grh_ae_floor_measure_mem, grh_ae_desc_conv_mem]
uses_definitions: [grh_pivot_modulus, grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_upper_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.exists_ne_zero_of_pivotModulus"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "18-21"
  statement_hash: "e3d69ac55aa9"
  proof_hash: "3f2896ead612"
---

## Statement

Let $`R`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Let $`m,l\in\mathbb N`$. Let $`T`$ be a matrix over $`R`$ indexed by $`\kappa\sqcup\{z\}`$, and assume that its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs, is Hermitian and invertible. Write $`G=U(J_T)`$ and let $`H_a\le G`$ be the floor subgroup. Thus $`H_a`$ fixes the basis vectors with floor strictly less than $`a`$, where the floor is $`b`$ for $`e_{b+1},e^*_{b+1}`$ ($`0\le b<\varrho`$), $`\varrho`$ for $`z`$, and $`\varrho+1`$ for the basis vectors indexed by $`\kappa`$.

Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`g,y\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be any function. Write $`\theta_a`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`a`$ and $`\theta_{\ge l+1}`$ for the [upper measure](../definitions/grh_upper_measure.md). The latter is the descending convolution $`\theta_{\varrho+1}*\cdots*\theta_{l+1}`$ when $`l+1\le\varrho+1`$, and the Dirac measure at the identity otherwise. Define the pivot modulus by

```math
\lvert k\rvert_l(g,y)=\int_G^-\left|\int_G k(t\sigma g,t\sigma y)\,d\theta_{\ge l+1}(t)\right|\,d\theta_l(\sigma).
```

The inner integral is the Bochner integral, with the convention that it is zero when its integrand is nonintegrable. The outer integral is the extended nonnegative lower integral. If $`\lvert k\rvert_l(g,y)\ne 0`$, then there exists $`x\in H_l`$ such that $`k(xg,xy)\ne 0`$.

## Proof

By [the almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), $`\theta_a`$-almost every element of $`G`$ belongs to $`H_a`$ for each $`a`$. Apply [the existence of a nonzero value on an almost-everywhere predicate](grh_exists_ne_zero_of_ae.md) to $`\theta_l`$, the predicate $`\sigma\in H_l`$, and the outer integrand defining $`\lvert k\rvert_l(g,y)`$. Since that lower integral is nonzero, there is a $`\sigma\in H_l`$ for which

```math
\left|\int_G k(t\sigma g,t\sigma y)\,d\theta_{\ge l+1}(t)\right|>0.
```

Since the norm of a Bochner integral is at most the integral of the norm,

```math
0<\left|\int_G k(t\sigma g,t\sigma y)\,d\theta_{\ge l+1}(t)\right|\le\int_G^- |k(t\sigma g,t\sigma y)|\,d\theta_{\ge l+1}(t).
```

The measure $`\theta_{\ge l+1}`$ is a descending convolution starting at $`l+1`$, with $`\max(\varrho+2-(l+1),0)`$ factors. The floor measures are s-finite, as required by [the almost-everywhere membership under descending convolution](grh_ae_desc_conv_mem.md). Indeed, the two measures supplied by $`F`$ are s-finite by the definition of a level, and the Dirac measure is finite. The earlier floor measures are convolutions of pushforwards of a weighted Haar measure and of a product of Haar measures in the Heisenberg coordinates. The Haar measures there are on locally compact, second-countable spaces and hence are $`\sigma`$-finite. Weighting a $`\sigma`$-finite measure by an extended nonnegative density gives an s-finite measure by writing the density as a countable sum of bounded densities on finite-measure pieces. Products and pushforwards preserve s-finiteness, as does convolution, which is the pushforward of the product under multiplication.

It follows from these two almost-everywhere membership results that $`t\in H_{l+1}`$ for $`\theta_{\ge l+1}`$-almost every $`t`$. In the empty-convolution case the identity belongs to $`H_{l+1}`$, so the same assertion holds. The lower integral in the norm bound is nonzero. A second application of the existence of a nonzero value therefore gives $`t\in H_{l+1}`$ with $`|k(t\sigma g,t\sigma y)|\ne 0`$. In particular, the complex kernel value itself is nonzero. Every basis vector fixed by the defining condition for $`H_l`$ is also fixed by that for $`H_{l+1}`$, so $`H_{l+1}\subseteq H_l`$. Subgroup closure gives $`x=t\sigma\in H_l`$. Associativity gives $`k(xg,xy)=k(t(\sigma g),t(\sigma y))\ne 0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FloorKernels.lean#L18-L21)

```lean
lemma exists_ne_zero_of_pivotModulus (h : F.pivotModulus l k g y ≠ 0) : ∃ x ∈ GT l,
  k (x * g) (x * y) ≠ 0 := (exists_ne_zero_of_ae ae_floorMeasure_mem h).elim fun σ
  h ↦ by grind [exists_ne_zero_of_ae (ae_descConv_mem ae_floorMeasure_mem) (ne_bot_of_le_ne_bot h.2
  (enorm_integral_le_lintegral_enorm _)), mul_mem, =_ mul_assoc, enorm_zero]
```
