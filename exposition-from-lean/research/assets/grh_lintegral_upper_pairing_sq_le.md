---
type: lemma
title: "A floor-integral bound for the squared upper pairing"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitri_group_of_mem_floor_group, grh_floor_weight_mul_left, grh_lintegral_floor_measure_congr, grh_floor_weight_ne_zero_and_ne_top]
uses_definitions: [grh_upper_pairing, grh_floor_measure, grh_weighted_square_sum, grh_floor_weight, grh_weighted_square, grh_place_2, grh_level_2, grh_upper_measure, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.lintegral_upperPairing_sq_le"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "23-26"
  statement_hash: "9061416045a4"
  proof_hash: "acde730a97ed"
---

## Statement

Let $`R`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs. Take $`m,l\in\mathbb N`$ and a square matrix $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(R)`$ whose split Gram matrix is Hermitian and invertible. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), and write $`G`$ for the unitary group of the split Gram matrix. For any $`x,g\in G`$ and any function $`k:G\times G\to\mathbb C`$, if $`l\le\varrho`$, then

```math
\int_G^- \bigl|(\mathrm{av}_{\ge l+1}k)(\sigma g,\sigma(gx))\bigr|^2\,d\theta_l(\sigma)
\le \frac{\mathsf b_l(k,x;g)}{\wp_l(g,gx)}.
```

Here $`\mathrm{av}_{\ge l+1}`$ is the [average over the upper floors](../definitions/grh_upper_pairing.md), $`\theta_l`$ is the [floor measure](../definitions/grh_floor_measure.md), $`\mathsf b_l(k,x;g)`$ is the [weighted square sum](../definitions/grh_weighted_square_sum.md), and $`\wp_l`$ is the [floor weight](../definitions/grh_floor_weight.md). The inequality is in $`[0,\infty]`$ and $`\int^-`$ denotes the lower Lebesgue integral. The upper average $`(\mathrm{av}_{\ge j}k)(a,b)`$ is the Bochner integral of $`u\mapsto k(ua,ub)`$ against the [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge j}`$, as in item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`w=\wp_l(g,gx)`$ and $`S_j(h)=\mathsf b_j(k,x;h)`$. Let $`f(\sigma)=|(\mathrm{av}_{\ge l+1}k)(\sigma g,\sigma(gx))|^2`$. Since $`l\le\varrho`$, we have $`l<\varrho+1`$. Unfolding the recursion for $`S_l`$ and using $`(\sigma g)x=\sigma(gx)`$ gives

```math
S_l(g)=\int_G^- \bigl(\wp_l(\sigma g,\sigma gx)f(\sigma)+S_{l+1}(\sigma g)\bigr)\,d\theta_l(\sigma).
```

Let $`H=H_l`$ be the floor subgroup fixing the basis below floor $`l`$. For $`\sigma\in H`$, [the inclusion of the floor group in the unitriangular group](grh_mem_unitri_group_of_mem_floor_group.md) gives $`\sigma\in Q_l`$. By [the invariance of the floor weight under the floor unitriangular subgroup](grh_floor_weight_mul_left.md), the weight $`\wp_l(\sigma g,\sigma gx)`$ is then $`w`$. Define $`q(\sigma)=wf(\sigma)`$ on $`H`$ and $`q(\sigma)=0`$ off $`H`$. By [the equality of lower integrals from agreement on the floor subgroup](grh_lintegral_floor_measure_congr.md), $`q`$ and $`wf`$ have the same nonnegative integral against $`\theta_l`$, since they agree on $`H`$. On $`H`$, $`q`$ is bounded by the displayed integrand because $`S_{l+1}`$ takes values in $`[0,\infty]`$. Off $`H`$ the same bound holds because $`q=0`$. Monotonicity of the nonnegative integral therefore gives

```math
\int_G^- wf(\sigma)\,d\theta_l(\sigma)=\int_G^- q(\sigma)\,d\theta_l(\sigma)\le S_l(g).
```

Apply [positivity and finiteness of floor weights](grh_floor_weight_ne_zero_and_ne_top.md) at floor $`l`$ with the stated place, Hermitian invertible split Gram matrix, and level $`F`$. The points $`g,x`$ lie in $`G`$, and the result gives $`0<\wp_l(g,gx)<\infty`$. Hence the constant $`w`$ can be pulled out, identifying the left-hand side with $`w\int_G^- f\,d\theta_l`$, including when the integral is infinite. Dividing by this positive finite number gives $`\int_G^- f\,d\theta_l\le S_l(g)/w`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FloorKernels.lean#L23-L26)

```lean
lemma lintegral_upperPairing_sq_le (hl : l ≤ 𝔰.ϱ) : ∫⁻ σ, ‖F.upperPairing (l + 1) k (σ * g)
  (σ * (g * x))‖ₑ ^ 2 ∂F.floorMeasure l ≤ F.weightedSquareSum k x l g
  / F.floorWeight l g x := by rw [weightedSquareSum]; simp_all [← lintegral_const_mul',
  ENNReal.le_div_iff_mul_le, mul_comm, lintegral_mono_fn', weightedSquare]
```
