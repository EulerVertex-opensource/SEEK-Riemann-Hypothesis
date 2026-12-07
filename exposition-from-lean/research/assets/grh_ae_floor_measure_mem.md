---
type: lemma
title: "Almost-Everywhere Membership in the Floor Subgroup"
status: draft
source:
  kind: note
depends_on: [grh_ae_mem_floor_unipotent, grh_measurable_set_floor_group, grh_measurable_floor_weyl, grh_floor_weyl_mem_floor_group]
uses_definitions: [grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2, grh_weyl_law, grh_heisenberg_measure, grh_floor_weyl, grh_floor_unipotent]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.ae_floorMeasure_mem"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "122-125"
  statement_hash: "a9c1dd069b5e"
  proof_hash: "7cea5525253e"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$ for these structures. Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and let $`m\in\mathbb N`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the unitary group of $`J_T`$, the group of invertible matrices $`x`$ satisfying $`x^*J_Tx=J_T`$, where $`x^*`$ is the conjugate transpose.

For every $`l\in\mathbb N`$ and every [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, almost every $`x\in G`$ with respect to the [floor measure](../definitions/grh_floor_measure.md) $`\theta_l`$ of $`F`$ belongs to $`H_l`$. Here $`H_l`$ is the subgroup of $`G`$ fixing each basis vector whose floor is strictly less than $`l`$. The vectors $`e_{a+1},e^*_{a+1}`$ have floor $`a`$ for $`0\le a<\varrho`$, the vector $`z`$ has floor $`\varrho`$, and the basis vectors indexed by $`\kappa`$ have floor $`\varrho+1`$.

## Proof

Fix $`l`$ and $`F`$. The subgroup $`H_l`$ is measurable by the [measurability of the floor subgroup](grh_measurable_set_floor_group.md). We use the four cases in the definition of $`\theta_l`$.

If $`l<\varrho`$, the floor measure is the multiplicative convolution $`\omega_l\ast_m\eta_l`$, where $`\omega_l`$ is the [Weyl law](../definitions/grh_weyl_law.md) and $`\eta_l`$ is the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at floor $`l`$. By definition, $`\omega_l`$ is the pushforward of the density-weighted volume on $`A`$ under $`c\mapsto s_l(c)^{-1}`$, where $`s_l(c)`$ is the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`l`$. Since [the floor Weyl element belongs to the floor subgroup](grh_floor_weyl_mem_floor_group.md), $`s_l(c)\in H_l`$ for every $`c\in A`$. Since $`H_l`$ is a subgroup, $`s_l(c)^{-1}\in H_l`$ for every $`c`$ as well. The inverse-valued map is measurable by the [measurability of the floor Weyl map](grh_measurable_floor_weyl.md) and measurability of inversion. Consequently, since $`H_l`$ is measurable, the almost-everywhere statement for the pushforward measure reduces to one on $`A`$, and it gives membership in $`H_l`$ for $`\omega_l`$-almost every element. By [almost-everywhere membership in the floor unipotent subgroup](grh_ae_mem_floor_unipotent.md), $`\eta_l`$-almost every element belongs to the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_l=H_l\cap\mathcal N_{< l+1}`$, hence to $`H_l`$. The Heisenberg measure $`\eta_l`$ is s-finite. Thus the fact that convolution preserves almost-everywhere membership in a measurable subgroup applies to the two almost-everywhere membership statements and the measurable subgroup $`H_l`$, giving the conclusion for $`\omega_l\ast_m\eta_l`$.

If $`l=\varrho`$, the floor measure is the measure $`\theta`$ of $`F`$. The first property required of $`\theta`$ in the definition of a level gives almost-everywhere membership in $`H_{\varrho}`$.

If $`l=\varrho+1`$, the floor measure is the measure $`\mu_H`$ of $`F`$. The first property required of $`\mu_H`$ in the definition of a level gives almost-everywhere membership in the Bessel middle subgroup $`\mathsf H`$, which is defined to be $`H_{\varrho+1}`$.

If $`l>\varrho+1`$, the floor measure is the Dirac measure at the group identity. The identity belongs to $`H_l`$, so the measurable complement of $`H_l`$ has Dirac measure zero. These four cases exhaust $`l\in\mathbb N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L122-L125)

```lean
lemma ae_floorMeasure_mem : ∀ᵐ x ∂F.floorMeasure l, x ∈ GT l := by
  fun_cases floorMeasure <;> simp [theta_spec, measureH_spec,
    ae_mem_mconv _ (eventually_and.1 ae_mem_floorUnipotent).1 measurableSet_floorGroup,
    ae_map_iff measurable_floorWeyl.fun_inv.aemeasurable, measurableSet_floorGroup, *]
```
