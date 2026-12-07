---
type: lemma
title: "Right-translation invariance of the descending stack measure"
status: draft
source:
  kind: note
depends_on: [grh_floor_group_eq_bot, grh_lintegral_floor_measure_mul_right, grh_mem_unitri_group_of_mem_floor_group, grh_dirac_mconv_heisenberg_measure_comm, grh_heisenberg_measure_mconv_dirac, grh_exists_floor_group_mul_floor_unipotent, grh_big_cell_measurable_and_conv_sfinite, grh_measurable_floor_weyl]
uses_definitions: [grh_stack_measure, grh_desc_conv, grh_place_2, grh_split_gram, grh_level_2, grh_heisenberg_measure, grh_floor_measure, grh_floor_unipotent, grh_floor_of, grh_fi_level, grh_weyl_law]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.stackMeasure_mconv_dirac"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "178-186"
  statement_hash: "b1e9b351390b"
  proof_hash: "060b622221d9"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, and let $`T`$ be a matrix over $`A`$ indexed by the middle basis of $`\mathfrak s`$. Let $`m\in\mathbb N`$, and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, formed by adjoining the $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the group of invertible matrices $`g`$ satisfying $`g^*J_Tg=J_T`$. For each $`a\in\mathbb N`$, let $`H_a`$ be the subgroup of $`G`$ fixing every basis vector of floor strictly less than $`a`$.

For arbitrary $`l,i\in\mathbb N`$, $`s\in G`$, and a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, write $`\mathsf m_{a,j}`$ for the [stack measure](../definitions/grh_stack_measure.md) of $`F`$. This measure is the [descending convolution](../definitions/grh_desc_conv.md) of the $`j`$ factors $`\eta_b*\theta_b`$ for $`b=a+j-1,\ldots,a`$, where $`\eta_b`$ is the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) of $`P`$ at floor $`b`$ and $`\theta_b`$ is the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`b`$. For $`j=0`$ the measure is $`\delta_1`$. If $`l+i=\varrho+2`$ and $`s\in H_l`$, then
```math
\mathsf m_{l,i}*\delta_s=\mathsf m_{l,i},
```
where $`*`$ is multiplicative convolution on $`G`$ and $`\delta_s`$ is the Dirac measure at $`s`$.

## Proof

Fix the ambient data and $`F`$. Induct on $`i`$, keeping $`l`$ and $`s`$ arbitrary. If $`i=0`$, then $`l=\varrho+2`$. Since [the floor subgroup is trivial at levels at least](grh_floor_group_eq_bot.md) $`\varrho+2`$, $`H_l=\{1\}`$, so $`s=1`$. The equality follows from $`\mathsf m_{l,0}=\delta_1`$ and $`\delta_1*\delta_1=\delta_1`$.

For the induction step, suppose $`l+(i+1)=\varrho+2`$ and $`s\in H_l`$. Let $`Q_a`$ be the subgroup of $`G`$ consisting of matrices with $`g_{pq}=\delta_{pq}`$ whenever $`\mathrm{lev}(q)\le\mathrm{lev}(p)`$ and either $`\max\{\mathrm{fl}(q),\mathrm{lev}(q)\}< a`$ or $`\varrho+1< a`$, where $`\mathrm{fl}`$ and $`\mathrm{lev}`$ are the [floor](../definitions/grh_floor_of.md) and [level](../definitions/grh_fi_level.md) of a basis index.

For every floor $`b`$, $`\eta_b`$ is s-finite by [part 3 of the Bruhat measure lemmas](grh_big_cell_measurable_and_conv_sfinite.md), since $`A`$ has the place structure $`P`$ and $`J_T`$ is Hermitian and invertible. For $`b<\varrho`$, $`\theta_b`$ is the convolution of the [Weyl measure](../definitions/grh_weyl_law.md) with $`\eta_b`$. The additive Haar measure on $`A`$ is $`\sigma`$-finite by local compactness and second countability. The place modulus is measurable, so its power in the Weyl density is measurable. Weighting Haar measure by this density preserves s-finiteness. On the set where the density is finite, restrict the weighted measure to finite Haar measure pieces and bounded density levels. On the set where it is infinite, the weighted measure is a countable sum of copies of the restricted Haar measure. The map sending a parameter to the inverse of its Weyl element is measurable by [measurability of the floor Weyl map](grh_measurable_floor_weyl.md) under the same hypotheses and continuity of inversion on $`G`$. The pushforward of the weighted measure is s-finite, as is the convolution of that pushforward with $`\eta_b`$, because products and pushforwards preserve s-finiteness. At $`b=\varrho`$ and $`b=\varrho+1`$, the two measures supplied by $`F`$ are s-finite by the level data, and above those floors $`\theta_b=\delta_1`$ is finite. These are the four cases in [s-finiteness of the floor measures of a level, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md), which applies to the place structure on the ring, the Hermitian invertible split Gram matrix, and the given level.

Each factor $`\eta_b*\theta_b`$ is now s-finite, so [part 6 of the Bruhat measure lemmas](grh_big_cell_measurable_and_conv_sfinite.md) gives s-finiteness of the descending stacks. Put $`\mu=\mathsf m_{l+1,i}`$ and $`\lambda=\mu*\eta_l`$, which is also s-finite. The recursion defining the [descending convolution](../definitions/grh_desc_conv.md) and associativity give $`\mathsf m_{l,i+1}=\lambda*\theta_l`$.

For $`t\in Q_{l+1}\cap H_l`$, the [factorization into the next floor subgroup and the floor unipotent subgroup](grh_exists_floor_group_mul_floor_unipotent.md) gives $`t=gu`$ with $`g\in H_{l+1}`$ and $`u`$ in the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_l`$. The trace-one data needed for this factorization are part of $`P`$. Since $`(l+1)+i=\varrho+2`$, the induction hypothesis gives $`\mu*\delta_g=\mu`$. Since [Dirac measures from the next floor subgroup commute with the Heisenberg measure](grh_dirac_mconv_heisenberg_measure_comm.md), $`\eta_l*\delta_g=\delta_g*\eta_l`$, and the [Dirac convolution invariance of the Heisenberg measure](grh_heisenberg_measure_mconv_dirac.md) gives $`\eta_l*\delta_u=\eta_l`$. Using associativity and $`\delta_g*\delta_u=\delta_{gu}`$, we obtain
```math
\lambda*\delta_t
=\mu*\eta_l*\delta_g*\delta_u
=\mu*\delta_g*\eta_l*\delta_u
=\mu*\eta_l
=\lambda.
```

Let $`f:G\to[0,\infty]`$ be measurable and set $`\Phi(y)=\int_G f(xy)\,d\lambda(x)`$. Multiplication on the Borel group $`G`$ is jointly measurable, and s-finite Tonelli gives measurability of $`\Phi`$. For $`t\in Q_{l+1}\cap H_l`$ and $`y\in G`$, integration against right convolution by a Dirac measure applied to the test function $`x\mapsto f(xy)`$ gives
```math
\Phi(ty)=\int_G f(xy)\,d(\lambda*\delta_t)(x)=\Phi(y).
```
Hence $`\Phi`$ is left invariant under $`Q_{l+1}\cap H_l`$. Also, since [the floor group](grh_mem_unitri_group_of_mem_floor_group.md) $`H_l`$ is contained in $`Q_l`$, $`s\in Q_l\cap H_l`$. Apply the [right-translation invariance of floor integrals for left-invariant functions](grh_lintegral_floor_measure_mul_right.md) with $`S=H_l`$ and the measurable function $`\Phi`$. Its subgroup inclusion is $`H_l\subseteq H_l`$, and its invariance and membership hypotheses are the two facts just proved. This yields
```math
\int_G\Phi(ys)\,d\theta_l(y)=\int_G\Phi(y)\,d\theta_l(y).
```
By integration against right convolution by a Dirac measure followed by reversing the order of integration in multiplicative convolution with test function $`z\mapsto f(zs)`$, the left-hand side is the integral of $`f`$ against $`(\lambda*\theta_l)*\delta_s`$. Indeed, the iterated integrand is $`f((xy)s)=f(x(ys))`$. By reversing the order of integration again, with test function $`f`$, the right-hand side is the integral of $`f`$ against $`\lambda*\theta_l`$. The two measures therefore agree on every measurable set, by testing with its indicator function. This proves the induction step.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L178-L186)

```lean
/-- If l + i = ϱ + 2, the convolution (η_{ϱ+1}∗θ_{ϱ+1}) ∗ ⋯ ∗ (η_l∗θ_l) of i factors is
invariant under right translation by every s in H_l. -/
lemma stackMeasure_mconv_dirac (h : l + i = 𝔰.ϱ + 2) (hs : s ∈ GT l) :
  F.stackMeasure l i ∗ₘ dirac s = F.stackMeasure l i := by
  induction i generalizing l s; simp_all [floorGroup_eq_bot]; apply ext_of_lintegral; intros
  rw [eq_comm, stackMeasure, descConv, ← mconv_assoc, lintegral_mconv_symm,
    ← lintegral_floorMeasure_mul_right le_rfl _ ⟨mem_unitriGroup_of_mem_floorGroup hs, hs⟩,
    mconv_assoc, lintegral_mconv_symm, lintegral_mconv_dirac] <;> try fun_prop
  simp_rw [← lintegral_mconv_dirac]
  grind [_=_ mconv_assoc, dirac_mconv_heisenbergMeasure_comm, heisenbergMeasure_mconv_dirac,
    exists_floorGroup_mul_floorUnipotent, =_ dirac_mconv_dirac]
```
