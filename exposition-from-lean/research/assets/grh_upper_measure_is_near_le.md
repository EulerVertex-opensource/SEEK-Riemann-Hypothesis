---
type: lemma
title: "Upper convolution mass bound from uniform floor bounds"
status: draft
source:
  kind: note
depends_on: [grh_upper_measure_eq_succ_mconv, grh_measurable_set_is_near, grh_of_floor_group_mul, grh_ae_desc_conv_mem, grh_ae_floor_measure_mem, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_measurable_floor_weyl, lib_tonelli_nonnegative]
uses_definitions: [grh_shape_n, grh_floor_mass_le, grh_upper_measure, grh_is_near, grh_desc_conv, grh_place_2, grh_split_gram, grh_level_2, grh_floor_measure, grh_bessel_u, grh_formalization_conventions, grh_weyl_law]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.upperMeasure_isNear_le"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "41-51"
  statement_hash: "ee2544887960"
  proof_hash: "4aa9eb2920ec"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) for those choices. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. Let $`\iota`$ be a finite index set, let $`m\in\mathbb N`$, and let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic planes to $`T`$, is Hermitian and invertible. Let $`G`$ be the group of invertible matrices preserving $`J_T`$, and fix a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$.

Write $`B_{\mathrm{box}}`$ for the box of $`F`$, $`Q_j`$ for the subgroup specified by the entry conditions in the definition of [nearness](../definitions/grh_is_near.md) (the block unitriangular subgroup for $`j>n`$), and $`\theta_j`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`j`$. For $`j\in\mathbb N`$ and $`d\in G`$, set
```math
E_j(d)=\{x\in G:\exists u\in Q_j,\ u(xd)\in B_{\mathrm{box}}\}.
```
Write $`\theta_{\ge l}`$ for the [upper measure](../definitions/grh_upper_measure.md), the descending convolution $`\theta_n*\cdots*\theta_l`$ when $`l\le n`$, with multiplication in the displayed order. For $`l>n`$, $`\theta_{\ge l}=\delta_1`$, the Dirac measure at the group identity.

Let $`V\in[0,\infty]`$. Suppose that for every $`a\in\{0,\ldots,n-1\}`$ and every $`d\in G`$, one has $`\theta_a(E_{a+1}(d))\le V`$. Then for every $`l\in\mathbb N`$ and every $`c\in G`$,
```math
\theta_{\ge l}(E_{n+1}(c))\le V^{\max(n-l,0)}.
```
The exponent represents $`n-l`$ in $`\mathbb N`$ by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). A zeroth power is $`1`$ for every $`V`$, including $`0`$ and $`\infty`$.

## Proof

The restricted nonnegative integral of the constant $`1`$ is the measure of the restriction set, so the stated floor bound says exactly that the floor-$`a`$ [mass](../definitions/grh_floor_mass_le.md) of the weight $`1`$ over near translates is at most $`V`$. Each $`E_j(d)`$ is measurable because it is the inverse image of the set $`\{g\in G:g\text{ is near at }j\}`$, which is measurable by [the measurability of the near set](grh_measurable_set_is_near.md), under right multiplication by $`d`$, which is measurable.

Induct on $`k=\max(n-l,0)`$, with the assertion at each $`k`$ ranging over every $`l`$ with that value of $`k`$ and every $`c\in G`$. If $`k=0`$, then $`l\ge n`$. For $`l=n`$, the convolution has one factor, so $`\theta_{\ge n}=\theta_n=\mu_H`$, the $`H`$-measure of $`F`$. The identity $`Q_{n+1}=\mathsf U`$ with the [block unitriangular subgroup](../definitions/grh_bessel_u.md) identifies the set $`E_{n+1}(c)`$ with the set in the last condition of the definition of a level. That condition bounds its mass by $`1`$. For $`l>n`$, the measure $`\theta_{\ge l}=\delta_1`$ gives every set mass at most $`1`$. This proves the bound $`V^0`$ in both cases.

For the induction step, let $`k=i+1`$. Then $`l< n`$ and $`\max(n-(l+1),0)=i`$. [The successor convolution identity for upper measures](grh_upper_measure_eq_succ_mconv.md) gives $`\theta_{\ge l}=\theta_{\ge l+1}*\theta_l`$. Part 1 of [s-finiteness of the floor measures of a level](grh_level_gauge_measure_sfinite_and_right_invariant.md) applies to the given level $`F`$ over the place $`A`$ with Hermitian invertible $`J_T`$. In the branch $`j<\varrho`$, the additive Haar volume on $`A`$ is $`\sigma`$-finite by local compactness and second countability. Partition $`A`$ into countably many measurable sets of finite Haar volume. On each piece, the restrictions of the weighted volume to the density layers $`[r,r+1)`$, $`r\in\mathbb N`$, are finite. Where the density is infinite, the weighted volume is the countable sum of copies of Haar volume restricted to that region of the piece. This gives an s-finite weighted volume. The inverse Weyl map is measurable by [measurability of the floor Weyl map](grh_measurable_floor_weyl.md) under the same place and Gram matrix hypotheses, together with measurability of inversion. Its pushforward is the s-finite [Weyl law](../definitions/grh_weyl_law.md).

The Heisenberg measure is s-finite by part 3 of [the Bruhat measure and convolution lemmas](grh_big_cell_measurable_and_conv_sfinite.md), which uses the place structure and the Hermitian invertibility of $`J_T`$. For $`j<\varrho`$ it is the image of the product of the finite-coordinate Haar volume and the skew Haar measure under the continuous map of part 5. The two parameter measures are $`\sigma`$-finite because a finite power of $`A`$ and the closed skew subgroup of $`A`$ are locally compact and second countable. Products and measurable pushforwards distribute over countable sums of finite measures and preserve finiteness on those summands. Thus the convolution of the Weyl law and the Heisenberg measure is s-finite. For $`j=\varrho`$ and $`j=n`$, s-finiteness is part of the level data, and for $`j>n`$ the Dirac measure is finite. The full family $`(\theta_j)_{j\in\mathbb N}`$ therefore meets the hypothesis of part 6 of [the Bruhat measure and convolution lemmas](grh_big_cell_measurable_and_conv_sfinite.md). Its descending recursion starts with a finite Dirac measure and convolves with an s-finite floor measure at each step, giving s-finiteness of $`\theta_{\ge l+1}`$ at length $`n-l`$ starting from $`l+1`$.

By the definition of convolution, the mass of $`E_{n+1}(c)`$ is the product measure of its inverse image under multiplication. This inverse image is measurable because group multiplication is measurable. Expand the product of $`\theta_{\ge l+1}`$ and $`\theta_l`$ as a double sum of products of finite measures. Apply [Tonelli's theorem for nonnegative functions](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) to the indicator of the inverse image for each finite pair and sum by monotone convergence. Taking $`y`$ as the outer integration variable and using $`x(yc)=(xy)c`$ gives
```math
\theta_{\ge l}(E_{n+1}(c))=\int_G \theta_{\ge l+1}(E_{n+1}(yc))\,d\theta_l(y).
```

Let $`H_{l+1}`$ be the subgroup fixing the basis below floor $`l+1`$. By [the almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md) and [its extension to descending convolutions](grh_ae_desc_conv_mem.md), $`\theta_{\ge l+1}`$-almost every $`x`$ belongs to $`H_{l+1}`$. Fix $`y\in G`$ with $`y\notin E_{l+1}(c)`$. If an $`x\in H_{l+1}`$ belonged to $`E_{n+1}(yc)`$, then $`x(yc)`$ would be near at $`n+1`$. Since $`l+1\le n+1`$, [removing a left floor-group factor from a near element](grh_of_floor_group_mul.md) would imply that $`yc`$ is near at $`l+1`$, which is precisely $`y\in E_{l+1}(c)`$. Thus $`E_{n+1}(yc)`$ lies in the $`\theta_{\ge l+1}`$-null complement of $`H_{l+1}`$ and has zero mass. For $`y\in E_{l+1}(c)`$, the induction hypothesis at $`l+1`$ with translate $`yc`$ bounds the same mass by $`V^i`$.

The integrand is therefore bounded by the function equal to $`V^i`$ on $`E_{l+1}(c)`$ and zero elsewhere. By monotonicity of the nonnegative integral, the formula for the integral of a constant over a measurable set, and the floor hypothesis at $`a=l`$ and $`d=c`$,
```math
\theta_{\ge l}(E_{n+1}(c))\le V^i\theta_l(E_{l+1}(c))\le V^iV=V^{i+1}.
```
These operations use extended nonnegative real arithmetic, with $`0\cdot\infty=0`$. This completes the induction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L41-L51)

```lean
/-- If every floor a ≤ ϱ has mass at most V, then for any l and c the measure θ_{ϱ+1} ∗ ⋯ ∗ θ_l
gives the σ with σc in 𝖴·(box) mass at most V^{ϱ+1−l}. -/
lemma Level.upperMeasure_isNear_le {V} (hV : ∀ a : Fin 𝔰.n, F.FloorMassLe a V 1) l c :
    F.upperMeasure l {g | F.IsNear (𝔰.ϱ + 2) (g * c)} ≤ V ^ (𝔰.n - l) := by
  induction' e : _ - l with i ih generalizing l c
  cases (by lia : l = 𝔰.n ∨ 𝔰.ϱ + 2 - l = 0) <;>
    simp [*, descConv, IsNear, measureH_spec, indicator_apply_le', -Subtype.exists]
  erw [upperMeasure_eq_succ_mconv,
    mconv_apply_eq_lintegral (measurable_mul_const c measurableSet_isNear)]
  simp [-upperMeasure, FloorMassLe] at *
  grw [← setLIntegral_eq_of_support_subset, ih, setLIntegral_const, hV ⟨l, by lia⟩ _ c.2, pow_succ]
  exacts [by lia, support_subset_iff'.2 fun _ _ ↦
    mono_null (by grind [IsNear.of_floorGroup_mul]) (ae_descConv_mem ae_floorMeasure_mem)]
```
