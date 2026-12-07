---
type: lemma
title: "Weyl translation invariance of stack integrals for left-invariant functions"
status: draft
source:
  kind: note
depends_on: [grh_desc_conv_add, grh_ae_stack_measure_mem, grh_mconv_comm_of_ae, grh_stack_measure_mconv_dirac, grh_commute_weyl_elem, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_stack_measure_ne_zero]
uses_definitions: [grh_weyl_elem, grh_stack_measure, grh_place_2, grh_split_gram, grh_level_2, grh_heisenberg_measure, grh_floor_measure, grh_group_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.lintegral_stackMeasure_mul_left"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "228-232"
  statement_hash: "5c742e3c955d"
  proof_hash: "fab8b2bb16d5"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, and let $`T`$ be an $`A`$-valued matrix on the middle index set of $`\mathfrak s`$. Assume its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for the unitary group with its Borel measurable structure.

Fix $`j,m\in\mathbb N`$, a function $`\Phi:G\to[0,\infty]`$, and a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$. Write $`\sigma_a=\eta_a*\theta_a`$, where $`\eta_a`$ is the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at floor $`a`$ and $`\theta_a`$ is the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`a`$, and $`*`$ denotes convolution in multiplication order. The [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{l,i}`$ is the convolution of the $`i`$ factors $`\sigma_{l+i-1},\ldots,\sigma_l`$ in descending order, with value $`\delta_1`$ for $`i=0`$. Write $`\mathsf m_i=\mathsf m_{0,i}`$ and assume that the [group measure](../definitions/grh_group_measure.md) $`\mathsf M=\mathsf m_{\varrho+2}`$ is a Haar measure on $`G`$.

For any $`p:\mathbb N\to A^\times`$, let $`w_p=w_{T,j}(p)`$ be the [Weyl element](../definitions/grh_weyl_elem.md). On the hyperbolic pair of each floor $`a<\min(j,\varrho)`$, it sends $`e_{a+1}`$ to $`p(a)e^*_{a+1}`$ and $`e^*_{a+1}`$ to $`\overline{p(a)}^{-1}e_{a+1}`$, and it fixes all remaining basis vectors. Let $`H_j`$ be the subgroup fixing every basis vector of floor strictly below $`j`$. The hyperbolic pair $`(e_{a+1},e^*_{a+1})`$ has floor $`a`$, the vector $`z`$ has floor $`\varrho`$, and the basis vectors of $`X_0`$ have floor $`\varrho+1`$.

If $`\Phi`$ is measurable, $`\Phi(hg)=\Phi(g)`$ for every $`h\in H_j`$ and $`g\in G`$, and $`j\le\varrho+2`$, then the extended nonnegative integrals satisfy

```math
\int_G \Phi(w_p^{-1}g)\,d\mathsf m_j(g)=\int_G\Phi(g)\,d\mathsf m_j(g).
```

## Proof

Put $`N=\varrho+2`$, $`k=N-j`$, $`\nu=\mathsf m_j`$, and $`\lambda=\mathsf m_{j,k}`$. Since $`j\le N`$, we have $`j+k=N`$. Each $`\theta_a`$ is s-finite by [s-finiteness of the floor measures of a level, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md) applied to $`F`$. Since $`J_T`$ is Hermitian and invertible, each $`\eta_a`$ is s-finite by [s-finiteness of Heisenberg measures, part 3](grh_big_cell_measurable_and_conv_sfinite.md). Thus $`\sigma_a`$ is s-finite as the image of the product of two s-finite measures under multiplication. Applying [s-finiteness of descending convolutions, part 6](grh_big_cell_measurable_and_conv_sfinite.md) to this family gives s-finiteness of $`\nu`$ and $`\lambda`$. Splitting the descending convolution after its first $`j`$ floors, counted from floor $`0`$, gives by [splitting a descending convolution into consecutive blocks](grh_desc_conv_add.md)

```math
\mathsf M=\lambda*\nu.
```

By [almost-everywhere membership in the floor subgroup for the stack measure](grh_ae_stack_measure_mem.md), $`h\in H_j`$ for $`\lambda`$-almost every $`h`$. Also, since $`j+k=N`$, the [right-translation invariance of the stack measure](grh_stack_measure_mconv_dirac.md) gives $`\lambda*\delta_h=\lambda`$ for every $`h\in H_j`$.

Set $`s=w_p^{-1}`$. Since [the Weyl element commutes with the subgroup fixing the lower floors](grh_commute_weyl_elem.md), each $`h\in H_j`$ commutes with $`w_p`$, hence also with $`s`$. For such $`h`$, the convolutions $`\delta_h*\delta_s`$ and $`\delta_s*\delta_h`$ are the point masses at $`hs`$ and $`sh`$, respectively, so they coincide. This equality holds for $`\lambda`$-almost every $`h`$. Applying [commutation of convolution under almost-everywhere commutation with Dirac measures](grh_mconv_comm_of_ae.md) to $`\lambda`$ and the finite measure $`\delta_s`$ gives $`\delta_s*\lambda=\lambda*\delta_s`$ by symmetry.

Put $`\nu'=\delta_s*\nu`$, the image of $`\nu`$ under $`g\mapsto sg`$, which is again s-finite. By associativity, commutation of $`\delta_s`$ with $`\lambda`$, and left invariance of Haar measure,
```math
\lambda*\nu'=(\lambda*\delta_s)*\nu=\delta_s*(\lambda*\nu)=\delta_s*\mathsf M=\mathsf M.
```
The Haar measure $`\mathsf M`$ is $`\sigma`$-finite since $`G`$ is second-countable and locally compact. Choose a strictly positive Borel function $`f`$ with $`\int_G f\,d\mathsf M<\infty`$. Define $`J(g)=\int_G f(hg)\,d\lambda(h)`$. This function is measurable by Tonelli, and $`J(ug)=J(g)`$ for $`u\in H_j`$ because $`\lambda*\delta_u=\lambda`$. By [nonvanishing of the stack measure](grh_stack_measure_ne_zero.md) at $`(0,N)`$, $`\mathsf M\ne0`$, so $`\mathsf M=\lambda*\nu`$ implies $`\lambda\ne0`$. Strict positivity of $`f`$ now gives $`J(g)>0`$ for every $`g`$.

For either $`\mu=\nu`$ or $`\mu=\nu'`$, Tonelli gives $`\int_G J\,d\mu=\int_G f\,d\mathsf M<\infty`$, so $`J(g)<\infty`$ for $`\mu`$-almost every $`g`$. Define the measurable test function $`q(x)=(\Phi(x)/J(x))f(x)`$ where $`J(x)<\infty`$, and set it to zero elsewhere. For each $`g`$ with $`J(g)<\infty`$, we have $`h\in H_j`$ for $`\lambda`$-almost every $`h`$. Left $`H_j`$-invariance of $`\Phi`$ and $`J`$ therefore gives
```math
\int_G q(hg)\,d\lambda(h)
=\frac{\Phi(g)}{J(g)}\int_G f(hg)\,d\lambda(h)
=\Phi(g),
```
where cancellation is valid because $`0< J(g)<\infty`$. Integrating against $`\mu`$ and using $`\lambda*\mu=\mathsf M`$ gives $`\int_G\Phi\,d\mu=\int_G q\,d\mathsf M`$ for both choices of $`\mu`$. Thus $`\int_G\Phi(sg)\,d\nu(g)=\int_G\Phi\,d\nu'=\int_G\Phi\,d\nu`$, as claimed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L228-L232)

```lean
/-- Let 𝖬 be a Haar measure, j ≤ ϱ+2, and w_p the Weyl element of length j. For measurable left
H_j-invariant Φ ≥ 0, ∫ Φ(w_p⁻¹g) d𝗆_j(g) = ∫ Φ(g) d𝗆_j(g). -/
lemma lintegral_stackMeasure_mul_left p (hΦ : Measurable Φ) (hi : (GT j).FixesLeft Φ) (hj : j ≤
  𝔰.ϱ + 2 := by lia) : ∫⁻ g, Φ ((weylElem j p)⁻¹ * g) ∂F.stackMeasure 0 j = ∫⁻ g,
  Φ g ∂F.stackMeasure 0 j := by apply (lintegral_mul_left_eq_of_factor (Nat.add_sub_of_le hj ▸
  descConv_add ..) ae_stackMeasure_mem _ (mconv_comm_of_ae (ae_stackMeasure_mem.mono
  _)).symm) <;> simp_all [stackMeasure_mconv_dirac, commute_weylElem, Commute.eq]
```
