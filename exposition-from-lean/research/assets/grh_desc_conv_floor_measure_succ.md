---
type: lemma
title: "Successor formula for descending convolution of floor measures"
status: draft
source:
  kind: note
depends_on: [grh_mconv_comm_of_ae, grh_ae_desc_conv_mem, grh_ae_floor_measure_mem, grh_commute_weyl_on, grh_measurable_floor_weyl, grh_big_cell_measurable_and_conv_sfinite, grh_level_gauge_measure_sfinite_and_right_invariant]
uses_definitions: [grh_desc_conv, grh_floor_measure, grh_weyl_law, grh_heisenberg_measure, grh_floor_weyl, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_on, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.descConv_floorMeasure_succ"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "136-140"
  statement_hash: "180952cb7c4f"
  proof_hash: "33ea10f588bb"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set and let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs, a finite middle index set $`\kappa`$, and a distinguished $`k_0\in\kappa`$. Let $`T`$ be an $`A`$-valued square matrix indexed by $`\kappa\sqcup\{z\}`$ and let $`m\in\mathbb N`$. Assume the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining the $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$, with the general linear group indexed by the rows and columns of $`J_T`$ and $`g^*`$ denoting conjugate transpose.

For $`l,i\in\mathbb N`$ and a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, write $`\theta_a`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`a`$. For $`a<\varrho`$, this measure is $`\omega_a\ast_m\eta_a`$, where $`\omega_a`$ is the [Weyl law](../definitions/grh_weyl_law.md) and $`\eta_a`$ is the [Heisenberg measure](../definitions/grh_heisenberg_measure.md). At $`a=\varrho`$ it is the measure $`\theta`$ of $`F`$, at $`a=\varrho+1`$ it is the measure $`\mu_H`$ of $`F`$, and for $`a>\varrho+1`$ it is $`\delta_1`$. The measure $`\omega_a`$ is the pushforward of $`\mathrm{mod}_A(c)^{|\kappa|+1+2\max(\varrho-a-1,0)}\,d\mathrm{vol}_A(c)`$ under $`c\mapsto s_a(c)^{-1}`$, where the [Weyl element](../definitions/grh_floor_weyl.md) $`s_a(c)`$ is the identity if $`a\ge\varrho`$ or $`c`$ is a nonunit. For $`a<\varrho`$, $`\eta_a`$ is the pushforward of $`\mathrm{vol}_{V_{a+1}}\otimes\mathrm{vol}_{A^-}`$ on $`V_{a+1}\times\{\beta\in A:\beta^*=-\beta\}`$ under the floor-$`a`$ Heisenberg element map. Here $`V_{a+1}`$ is the coordinate space on basis indices of floor at least $`a+1`$, and $`\mathrm{vol}_{A^-}`$ is the Haar measure on the skew-adjoint elements given by $`P`$.

Write $`\ast_m`$ for multiplicative convolution, the pushforward of the product measure under $`(x,y)\mapsto xy`$. Let $`D(a,j)=\theta_{a+j-1}\ast_m\cdots\ast_m\theta_a`$ be the [descending convolution](../definitions/grh_desc_conv.md), so that $`D(a,0)=\delta_1`$ and $`D(a,j+1)=D(a+1,j)\ast_m\theta_a`$ for $`a,j\in\mathbb N`$. If $`l<\varrho`$, then the following equality holds as measures on $`G`$ for every $`i\in\mathbb N`$, including $`i=0`$.

```math
D(l,i+1)=\bigl(\omega_l\ast_m D(l+1,i)\bigr)\ast_m\eta_l.
```

## Proof

The Haar volume on the locally compact Polish ring $`A`$ is σ-finite, since $`A`$ has a countable cover by relatively compact open sets of finite measure. The skew-adjoint elements $`A^-`$ form a closed additive subgroup because involution and negation are continuous. With the subspace topology, $`A^-`$ is locally compact and second countable, so the same compact-cover argument gives σ-finiteness of its Haar measure.

At every floor $`a`$, the Weyl density is a measurable power of the place modulus, with the subtraction in the exponent as in item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). An extended nonnegative measurable density is a countable sum of bounded measurable densities, for example by decomposing it into successive unit-height layers. Restricting each bounded density to the pieces of a countable measurable partition of finite volume writes the weighted measure as a countable sum of finite measures. Pushing forward by the measurable floor Weyl map followed by inversion preserves this property, so every $`\omega_a`$ is s-finite.

For $`a<\varrho`$, the coordinate index set of $`V_{a+1}`$ is finite, so its volume is a finite product of copies of the σ-finite Haar volume on $`A`$. Taking the product with the σ-finite skew Haar measure again gives a σ-finite measure. The Heisenberg map is continuous for the given place and Hermitian invertible $`J_T`$, so its measurable pushforward is s-finite. For $`a\ge\varrho`$, $`\eta_a=\delta_1`$ is finite. These are the product and Dirac branches in [parts 3 and 5 of the Bruhat measure lemmas](grh_big_cell_measurable_and_conv_sfinite.md).

Equip $`G`$ with its Borel structure from the matrix topology, which agrees with the topology recording both a matrix and its inverse by the inverse formula below. Matrix multiplication is jointly continuous, hence jointly measurable for the product Borel structure because $`G`$ is second countable. Convolution preserves s-finiteness by taking the product of each pair of finite summands and pushing it forward under multiplication. Thus $`\theta_a`$ is s-finite for $`a<\varrho`$. At $`a=\varrho`$ and $`a=\varrho+1`$ the level $`F`$ supplies s-finiteness, and above those floors the Dirac mass is finite. These are the cases of [s-finiteness of the floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md). With every $`\theta_a`$ s-finite, [part 6 of the Bruhat measure lemmas](grh_big_cell_measurable_and_conv_sfinite.md) applies to their descending convolution. Induct on the length with arbitrary starting floor $`a`$. The measure $`D(a,0)=\delta_1`$ is finite, and $`D(a,j+1)=D(a+1,j)\ast_m\theta_a`$ is s-finite by the induction hypothesis at $`a+1`$ and s-finiteness of $`\theta_a`$.

Put $`\mu=D(l+1,i)`$. To reassociate the convolution, integrate a nonnegative measurable test function against both bracketings. Joint measurability of multiplication and s-finiteness of $`\omega_l`$ and $`\eta_l`$ allow Tonelli to expand both as iterated integrals in the order $`d\eta_l(z)\,d\omega_l(y)\,d\mu(x)`$. Their integrands agree because $`x(yz)=(xy)z`$. The recursion and the branch selected by $`l<\varrho`$ now give

```math
D(l,i+1)=\mu\ast_m\theta_l
=\mu\ast_m(\omega_l\ast_m\eta_l)
=(\mu\ast_m \omega_l)\ast_m\eta_l.
```

Let $`H_a`$ be the subgroup fixing every basis vector of floor strictly below $`a`$. By [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), for each $`a`$ the measure $`\theta_a`$ gives almost-everywhere membership in $`H_a`$. Applying [almost-everywhere membership in a floor subgroup under descending convolution](grh_ae_desc_conv_mem.md) at starting floor $`l+1`$ and length $`i`$ gives $`h\in H_{l+1}`$ for $`\mu`$-almost every $`h`$. Fix such an $`h`$. For each $`c\in A`$, the Weyl element $`s_l(c)`$ is the [Weyl isometry on the selected pairs](../definitions/grh_weyl_on.md) for the predicate $`a=l`$ and constant parameter $`c`$. Each floor selected by that predicate lies strictly below $`l+1`$. Thus the [commutation of a Weyl exchange with the floor subgroup](grh_commute_weyl_on.md) gives commutation of $`s_l(c)`$ with $`h`$. Its inverse also commutes with $`h`$, so $`h s_l(c)^{-1}=s_l(c)^{-1}h`$ for every $`c`$.

Let $`\lambda`$ be the weighted volume defining $`\omega_l`$ and write $`f(c)=s_l(c)^{-1}`$. The map $`c\mapsto s_l(c)`$ is measurable by the [measurability of the floor Weyl map](grh_measurable_floor_weyl.md). Inversion on $`G`$ is continuous, since on this group it is given by $`g^{-1}=J_T^{-1}g^*J_T`$, and multiplication and involution are continuous in the place topology. Left and right translations are also continuous, hence measurable in the Borel structure on $`G`$. Convolution with a Dirac measure $`\delta_h`$ on either side is the pushforward by the corresponding translation. Composing the pushforwards therefore yields

```math
\delta_h\ast_m \omega_l=(c\mapsto h f(c))_*\lambda
=(c\mapsto f(c)h)_*\lambda=\omega_l\ast_m\delta_h.
```

This is the almost-everywhere Dirac commutation hypothesis of [commutation of convolution under almost-everywhere commutation with Dirac measures](grh_mconv_comm_of_ae.md) for $`\mu`$ and $`\omega_l`$. Both $`\mu`$ and $`\omega_l`$ are s-finite by the arguments above, so that result gives $`\mu\ast_m \omega_l=\omega_l\ast_m\mu`$. Substituting into the associativity identity proves the formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L136-L140)

```lean
lemma descConv_floorMeasure_succ (h : l < 𝔰.ϱ) : descConv F.floorMeasure l (i + 1) = (weylLaw l ∗ₘ
  descConv F.floorMeasure (l + 1) i) ∗ₘ heisenbergMeasure l := by rw [descConv, floorMeasure,
  ite_eq_left h, ← mconv_assoc, mconv_comm_of_ae ((ae_descConv_mem ae_floorMeasure_mem).mono fun s k
  ↦ by simp (disch := first | fun_prop | lia) [dirac_mconv, mconv_dirac, Measure.map_map,
  comp_def, floorWeyl, (commute_weylOn _ k).inv_left.eq])]
```
