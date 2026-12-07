---
type: lemma
title: "A squared bound for the form majorant under a floor-volume cap"
status: draft
source:
  kind: note
depends_on: [grh_sq_lintegral_le_self_norm_product, grh_exists_ne_zero_of_pivot_modulus, grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_lintegral_upper_pairing_sq_le, grh_one_le_lambda, grh_pivot_modulus_sq_le_of_capped, grh_weyl_elem_mul_left_comm, grh_of_floor_group_mul, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_measurable_set_is_near, grh_mem_unitri_group_of_mem_bessel_u]
uses_definitions: [grh_floor_mass_le, grh_is_near, grh_weyl_elem, grh_floor_values, grh_form_majorant, grh_volume_exponent, grh_self_norm_product, grh_global_const, grh_shape_n, grh_weyl_ratio, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_is_bessel, grh_bessel_u, grh_simple_root_sum, grh_is_head, grh_group_measure, grh_stack_measure, grh_floor_measure, grh_close_pairs, grh_translate_pairing, grh_weighted_square_sum, grh_floor_weight, grh_pivot_modulus, grh_upper_pairing, grh_upper_measure, grh_is_pairing_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.formMajorant_sq_le"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "368-380"
  statement_hash: "c48da27b56f5"
  proof_hash: "e0beaaf9d826"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$, with additive character $`\psi`$. Let $`\iota`$ be a finite index set, $`m,j\in\mathbb N`$, and $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished element of $`\kappa`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for its unitary group. Fix a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, maps $`p,q\colon\mathbb N\to A^\times`$, a finite index set $`I`$, maps $`W,W'\colon G\to\mathbb C^I`$ with the Euclidean inner product, an element $`x\in G`$, and a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$, with parameter $`\Lambda`$ and size sets $`B_i`$.

Write $`g_F`$ for the unit of $`F`$, $`B_{\mathrm{box}}`$ for its box, $`C_{\mathrm{pos}}`$ for its positions, and $`\mathcal B_F`$ for its ball, and let $`Q_l`$ be the subgroup of $`G`$ unitriangular on the first $`l`$ frame vectors. A point $`h\in G`$ is [near at floor](../definitions/grh_is_near.md) $`l`$ if $`Q_lh`$ meets $`B_{\mathrm{box}}`$. Assume that $`W`$ is cut for $`F`$ and $`W'`$ is [Bessel](../definitions/grh_is_bessel.md) of frequency $`g_F^{-1}`$. Here a Bessel function $`U`$ of frequency $`\eta`$ is strongly measurable, uniformly norm-bounded, and satisfies $`U(uh)=\psi(\eta\,\sigma_T(u))U(h)`$ for every $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ and $`h\in G`$, where $`\sigma_T(u)`$ is the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md) of $`u`$. Being cut means that $`W`$ is Bessel of frequency $`g_F^{-1}`$ and that whenever $`W(h)\ne0`$, some $`u\in\mathsf U`$ satisfies $`uh\in B_{\mathrm{box}}`$. Assume also that $`j\le\varrho`$, that $`p`$ is a [head](../definitions/grh_is_head.md) of length $`j`$ for the size of $`\Gamma`$, and that $`x\in C_{\mathrm{pos}}`$. The head condition means that for each $`l\in\mathbb N`$ with $`l\le j`$, the inverse of $`\prod_{0\le a< l}p(a)`$, viewed in $`A`$, belongs to $`B_1`$. Assume that the [group measure](../definitions/grh_group_measure.md) $`\mathsf M=\mathsf m_{0,\varrho+2}`$ of $`F`$, its [stack measure](../definitions/grh_stack_measure.md) from floor $`0`$ to $`\varrho+2`$, is a Haar measure.

Let $`\sigma,V\in[0,\infty]`$. Write $`\theta_j`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`j`$. Assume that for every $`h\in G`$, the set of $`t\in G`$ for which $`th`$ is near at floor $`j+1`$ has $`\theta_j`$-mass at most $`V`$. Assume $`1\le V`$ and that for every $`y\in G`$, $`W'(y)\ne0`$ implies that $`y`$ is near at floor $`j`$. Put $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$, the [Weyl elements](../definitions/grh_weyl_elem.md) of length $`j`$. Assume that if $`\sigma<1`$, then for every $`y\in G`$ with $`\langle W(y),W(yx)\rangle_{\mathbb C}\ne0`$ for which $`w_p^{-1}y`$ and $`w_q^{-1}(yx)`$ are both near at floor $`j`$, there exists $`a\in\{0,\ldots,\varrho-1\}`$ with $`j\le a`$ and $`\mathrm{vol}(\mathfrak g_a(y,yx))\le\sigma`$. Here the set of [floor values](../definitions/grh_floor_values.md) $`\mathfrak g_a(y,yx)`$ is the set of $`e_a^*`$-coordinates, with zero-based floor indices, of vectors $`v`$ whose $`e_b^*`$-coordinates vanish for all $`b< a`$ and for which $`(y^{-1}v,(yx)^{-1}v)\in\mathcal B^{(2)}`$. A pair $`(v_1,v_2)`$ is in the set $`\mathcal B^{(2)}`$ of [close pairs](../definitions/grh_close_pairs.md) when $`v_1`$ and $`g_F^{-1}(v_1-v_2)`$ both belong to $`\mathcal B_F`$.

Let $`s_F=\max\{|\iota|-(3(\varrho+1)+1+m),0\}`$ be the [volume exponent](../definitions/grh_volume_exponent.md) of $`F`$. Write $`\mathcal Q_j^+(x)`$ for the [form majorant](../definitions/grh_form_majorant.md) of $`(j,p,q,W,W')`$ at $`x`$ and $`\mathsf D_j(p,q,W,W';x)`$ for the [self-norm product](../definitions/grh_self_norm_product.md) of $`\Gamma`$. Then, in the extended nonnegative reals,

```math
\mathcal Q_j^+(x)^2\le\sigma^{s_F}V^2\mathsf D_j(p,q,W,W';x).
```

Powers use the natural-number exponent convention, including $`0^0=1`$, and products use $`0\cdot\infty=0`$.

## Proof

Define the two kernels on $`G\times G`$ by $`k_0(u,v)=\langle W(u),W(v)\rangle_{\mathbb C}`$ and $`k_1(u,v)=\langle W(u),W'(w_q^{-1}w_pv)\rangle_{\mathbb C}`$; the second is the [translate pairing](../definitions/grh_translate_pairing.md) by the [Weyl ratio](../definitions/grh_weyl_ratio.md) $`w_q^{-1}w_p`$. Since [the self-pairing of a cut Bessel function is a pairing kernel at every floor](grh_is_pairing_kernel_self.md) and [a Weyl-translated Bessel pairing is a pairing kernel](grh_is_pairing_kernel_translate_pairing.md), these are pairing kernels at floor $`j`$ with twists $`1`$ and $`w_q^{-1}w_p`$, respectively. For $`i\in\{0,1\}`$ and $`h\in G`$, write $`\mathsf b_j(k_i,x;h)`$ for the [weighted square sum](../definitions/grh_weighted_square_sum.md) of $`k_i`$ at position $`x`$, $`\wp_j(h,hx)`$ for the [floor weight](../definitions/grh_floor_weight.md), and

```math
P_i(h)=\lvert k_i\rvert_j(h,hx),\qquad
R_i(h)=\frac{\mathsf b_j(k_i,x;h)}{\wp_j(h,hx)},
```

where $`\lvert k_i\rvert_j`$ is the [pivot modulus](../definitions/grh_pivot_modulus.md). These quotients use extended nonnegative real division, with $`r/0=r\cdot\infty`$, including $`0/0=0`$. Put $`n=\varrho+1`$, let $`C_\Gamma=\Lambda^{10^6n^3}`$ be the [global constant](../definitions/grh_global_const.md) of $`\Gamma`$, and put $`f(y)=P_0(y)P_1(w_p^{-1}y)`$. The form majorant is the nonnegative integral of $`f`$ against the stack measure $`\mathsf m_{0,j}`$. By the [squared integral bound by the gauge self-norm product](grh_sq_lintegral_le_self_norm_product.md) with $`K=\sigma^{s_F}V^2`$, it suffices to prove, for every $`y\in G`$ with $`f(y)\ne0`$,

```math
f(y)^2\le K C_\Gamma R_0(y)R_1(w_p^{-1}y).
```

First, for either kernel and any $`h\in G`$, one has $`P_i(h)^2\le V R_i(h)`$. To see this, let $`U_i=\mathrm{av}_{\ge j+1}k_i`$ denote the kernel [averaged over the upper floors](../definitions/grh_upper_pairing.md) from $`j+1`$ on. The [upper measure](../definitions/grh_upper_measure.md) at $`j+1`$ is the descending convolution of the floor measures from $`\varrho+1`$ down to $`j+1`$, each s-finite by [part 1 of the floor-measure result](grh_level_gauge_measure_sfinite_and_right_invariant.md), and hence is s-finite by [part 6 of the convolution result](grh_big_cell_measurable_and_conv_sfinite.md). By the [pairing-kernel conditions](../definitions/grh_is_pairing_kernel.md) and continuity of multiplication, $`((a,b),s)\mapsto k_i(sa,sb)`$ is jointly measurable, and the uniform bound on the integral of its norm makes each $`s`$-section integrable. Applying [parameter integration, part 1](grh_big_cell_measurable_and_conv_sfinite.md), with parameter $`(a,b)`$ and values in $`\mathbb C`$, gives joint measurability of $`U_i`$.

Put $`A_i(t)=U_i(th,t(hx))`$. This function is measurable by continuity of the two right translations. Its measurable nonzero set $`E_i`$ lies in $`N_h=\{t:th\text{ is near at floor }j+1\}`$ by the support condition for a pairing kernel. Right translation pulls back the [measurable near set](grh_measurable_set_is_near.md) to $`N_h`$, and the [floor-mass hypothesis](../definitions/grh_floor_mass_le.md) with constant weight $`1`$ gives $`\theta_j(E_i)\le\theta_j(N_h)\le V`$. The squared pivot estimate for pairing kernels specializes here to the weights $`1`$ and $`|A_i|^2`$. Indeed, $`P_i(h)=\int_{E_i}|A_i|\,d\theta_j`$, so extended nonnegative Cauchy–Schwarz on $`E_i`$ gives

```math
P_i(h)^2\le \theta_j(E_i)\int_{E_i}|A_i|^2\,d\theta_j.
```

If the squared integral is zero, $`A_i=0`$ almost everywhere and the pivot is zero even when $`V=\infty`$. If the squared integral is positive and $`V=\infty`$, the bound by $`V`$ times that integral is automatic. Since $`A_i`$ vanishes off $`E_i`$, monotonicity gives in all cases

```math
P_i(h)^2\le V\int_G |U_i(th,t(hx))|^2\,d\theta_j(t)\le V R_i(h),
```

where the last step is the [floor-integral bound for the squared upper pairing](grh_lintegral_upper_pairing_sq_le.md), using $`j\le\varrho`$.

If $`1\le\sigma`$, applying both pivot estimates gives $`f(y)^2\le V^2R_0(y)R_1(w_p^{-1}y)`$. Since $`s_F`$ is a natural number, $`1\le\sigma^{s_F}`$. Also $`1\le C_\Gamma`$ because [the gauge parameter is at least one](grh_one_le_lambda.md). Monotonicity of multiplication yields the required pointwise bound.

Now suppose $`\sigma<1`$ and fix $`y`$ with $`f(y)\ne0`$. Let $`H_j`$ be the floor subgroup fixing the first $`j`$ hyperbolic pairs. The second pivot is nonzero, so since [a nonzero pivot modulus gives a nonzero kernel value on the floor subgroup](grh_exists_ne_zero_of_pivot_modulus.md), there is $`t\in H_j`$ such that

```math
k_1(tw_p^{-1}y,t(w_p^{-1}yx))\ne0.
```

Elements of $`H_j`$ commute with the length-$`j`$ Weyl elements and their inverses, by [commutation of Weyl elements with the floor subgroup](grh_weyl_elem_mul_left_comm.md). Expanding $`k_1`$ thus gives $`W(tw_p^{-1}y)\ne0`$ and $`W'(tw_q^{-1}yx)\ne0`$, since an inner product with either argument zero is zero. Cutness gives $`u\in\mathsf U`$ with $`u(tw_p^{-1}y)\in B_{\mathrm{box}}`$. Since [the Bessel unipotent subgroup is contained in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$, this $`u`$ witnesses nearness of $`tw_p^{-1}y`$ at floor $`j`$. The support hypothesis on $`W'`$ gives nearness of $`tw_q^{-1}yx`$ at the same floor.

For any $`r\in H_j`$ with $`k_0(ry,r(yx))\ne0`$, put $`z=ry`$ and $`b=tr^{-1}\in H_j`$. Commutation gives $`b(w_p^{-1}z)=tw_p^{-1}y`$ and $`b(w_q^{-1}(zx))=tw_q^{-1}yx`$. [Removing a left floor-group factor from a near element](grh_of_floor_group_mul.md), applied to each equality with both floor indices equal to $`j`$, shows that $`w_p^{-1}z`$ and $`w_q^{-1}(zx)`$ are near at floor $`j`$. The nonzero self-pairing at $`z`$ now lets us apply the cap hypothesis. It gives a floor $`a`$ with $`j\le a<\varrho`$ and $`\mathrm{vol}(\mathfrak g_a(ry,ryx))\le\sigma`$. This proves the cap condition for every such $`r`$ required by the [squared pivot modulus bound under a floor-volume cap](grh_pivot_modulus_sq_le_of_capped.md) for the first kernel. Using $`x\in C_{\mathrm{pos}}`$, that estimate gives

```math
P_0(y)^2\le \sigma^{s_F}\bigl(\Lambda^{10^4n}\bigr)^{\varrho-j}R_0(y)\le\sigma^{s_F} C_\Gamma R_0(y).
```

Indeed $`\varrho-j`$ is a nonnegative natural number with $`\varrho-j\le n\le100n^2`$. Thus $`10^4n(\varrho-j)\le10^6n^3`$, and powers of $`\Lambda\ge1`$ are monotone in their natural-number exponent. Multiplying by the second pivot bound gives

```math
f(y)^2\le\sigma^{s_F} C_\Gamma V R_0(y)R_1(w_p^{-1}y)\le K C_\Gamma R_0(y)R_1(w_p^{-1}y),
```

using $`V\le V^2`$ from $`1\le V`$. Both cases verify the pointwise hypothesis of the squared integral bound by the gauge self-norm product, which yields the claimed bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L368-L380)

```lean
/-- Let 𝖬 be Haar, W cut, W' Bessel and zero off points near at j ≤ ϱ, p a head, x a position,
floor j of mass ≤ V, V ≥ 1. Then 𝓘_j⁺(x)² ≤ σ^s V² 𝖣_j(x), provided σ ≥ 1 or ⟨Wy, W(yx)⟩ ≠ 0
with w_p⁻¹y, w_q⁻¹yx near at j forces vol 𝔤_a(y, yx) ≤ σ for some j < a ≤ ϱ. -/
lemma Gauge.formMajorant_sq_le {σ V} (v : F.FloorMassLe j V 1) (u : 1 ≤ V) (n : ∀ {y}, W' y ≠ 0 →
  F.IsNear j y) (c : σ < 1 → ∀ y, ⟪W y, W (y * x)⟫_ℂ ≠ 0 → F.IsNear j ((weylElem j p)⁻¹ * y) →
  F.IsNear j ((weylElem j q)⁻¹ * (y * x)) → ∃ a : Fin _, j ≤ a ∧ volume (F.floorValues a y x) ≤ σ) :
  F.formMajorant j p q W W' x ^ 2 ≤ σ ^ F.volumeExponent * V ^ 2 * Γ.selfNormProduct j p q W W' x :=
  Γ.sq_lintegral_le_selfNormProduct hk hk' hj hp hx fun y e ↦ by
  obtain ⟨⟨τ, b, _⟩, k, k'⟩ := exists_ne_zero_of_pivotModulus (right_ne_zero_of_mul e),
    Γ.isPairingKernel_self hk j, Γ.isPairingKernel_translatePairing hk hk' ..
  grw [mul_pow, k'.pivotModulus_sq_le v, lintegral_upperPairing_sq_le hj]; by_cases! l : 1 ≤ σ <;>
    [grw [k.pivotModulus_sq_le v, lintegral_upperPairing_sq_le hj, globalConst, ← Γ.one_le_Lambda, ←
    l]; grw [Γ.pivotModulus_sq_le_of_capped k hx fun ρ a e ↦
    c l _ ?_ (.of_floorGroup_mul (hk.isNear_of_ne_zero ?_) (div_mem b a)) (.of_floorGroup_mul (n
    ?_) (div_mem b a)), (by lia : _ - j ≤ 100 * 𝔰.n ^ 2), ← le_self_pow u two_ne_zero]] <;>
    first | ring_nf; rfl | intro; simp_all [weylRatio, ← (weylElem_mul_left_comm _).2] | bound
```
