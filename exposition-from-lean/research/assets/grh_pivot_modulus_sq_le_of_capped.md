---
type: lemma
title: "Squared pivot modulus bound under a floor-volume cap"
status: draft
source:
  kind: note
depends_on: [grh_exists_ne_zero_of_pivot_modulus, grh_floor_mass_le_floor_weight_div, grh_one_le_lambda, grh_floor_values_mul, grh_mem_unitri_group_of_mem_floor_group, grh_floor_weight_succ, grh_floor_weight_mul_left, grh_big_cell_measurable_and_conv_sfinite, grh_floor_weight_ne_zero_and_ne_top, grh_level_gauge_measure_sfinite_and_right_invariant, grh_lintegral_floor_measure_congr, grh_measurable_set_is_near, grh_measurable_weighted_square_sum, grh_upper_measure_eq_succ_mconv, lib_bochner_integral_basic, lib_fubini_tonelli, lib_tonelli_nonnegative]
uses_definitions: [grh_is_pairing_kernel, grh_floor_values, grh_pivot_modulus, grh_volume_exponent, grh_shape_n, grh_weighted_square_sum, grh_floor_weight, grh_weighted_square, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_close_pairs, grh_floor_measure, grh_upper_pairing, grh_floor_mass_le]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.pivotModulus_sq_le_of_capped"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "101-115"
  statement_hash: "1a43af1838ba"
  proof_hash: "e2f4d2fc8de6"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`m,j\in\mathbb N`$, and let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs and $`n=\varrho+1`$. Let $`T`$ be a matrix on the middle index set of $`\mathfrak s`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ and $`H_r`$ for the subgroup of $`G`$ whose columns of floor strictly less than $`r`$ agree with the corresponding columns of the identity matrix. The floors of the hyperbolic pair indexed by $`a\in\{0,\ldots,\varrho-1\}`$, the distinguished middle vector, and the remaining middle basis vectors are $`a`$, $`\varrho`$, and $`\varrho+1`$, respectively.

Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with positions $`C_{\mathrm{pos}}`$, let $`x\in G`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, with parameter $`\Lambda`$. Take $`k\colon G\times G\to\mathbb C`$, $`d\in G`$, $`\varepsilon\in[0,\infty]`$, $`l\in\mathbb N`$, and $`g\in G`$. Assume that $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$ and $`x\in C_{\mathrm{pos}}`$. For $`h\in G`$ and $`0\le a<\varrho`$, put $`V_a(h)=\mathrm{vol}(\mathfrak g_a(h,hx))`$. Here the set of [floor values](../definitions/grh_floor_values.md) $`\mathfrak g_a(h,hx)`$ is the set of $`e_a^*`$-coordinates of vectors $`w`$ with $`(h^{-1}w,(hx)^{-1}w)`$ in the set $`\mathcal B^{(2)}`$ of [close pairs](../definitions/grh_close_pairs.md) and with $`e_b^*`$-coordinate zero for every $`b< a`$, using zero-based pair indices. Suppose that for every $`\sigma\in H_l`$ with $`k(\sigma g,\sigma(gx))\ne0`$, there exists an integer $`a`$ with $`l\le a<\varrho`$ and $`V_a(\sigma g)\le\varepsilon`$.

Let $`s_F=\max\{|\iota|-(3n+1+m),0\}`$ be the [volume exponent](../definitions/grh_volume_exponent.md), set $`C=\Lambda^{10^4n}`$, and let $`\theta_r`$ be the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`r`$. Write $`\mathrm{av}_{\ge r}k`$ for the [simultaneous left-translate average](../definitions/grh_upper_pairing.md) of $`k`$ against $`\theta_{\varrho+1}*\cdots*\theta_r`$ for $`r\le\varrho+1`$, with the point mass at the identity used for $`r>\varrho+1`$. Define the [floor weight](../definitions/grh_floor_weight.md), [weighted square](../definitions/grh_weighted_square.md), and [weighted square sum](../definitions/grh_weighted_square_sum.md) at the fixed position $`x`$ by
```math
\wp_r(h,hx)=\prod_{0\le a<\min(r,\varrho)}V_a(h)^{s_F},\qquad
\mathsf A_r(h)=\wp_r(h,hx)\,\bigl\lvert (\mathrm{av}_{\ge r+1}k)(h,hx)\bigr\rvert^2,
```
```math
\mathsf b_r(h)=
\begin{cases}
\displaystyle\int_G\bigl(\mathsf A_r(\sigma h)+\mathsf b_{r+1}(\sigma h)\bigr)\,d\theta_r(\sigma),&r\le\varrho,\\
0,&r>\varrho.
\end{cases}
```
Then
```math
\left(\int_G\bigl\lvert (\mathrm{av}_{\ge l+1}k)(\sigma g,\sigma(gx))\bigr\rvert\,d\theta_l(\sigma)\right)^2
\le \varepsilon^{s_F} C^{\max(\varrho-l,0)}\frac{\mathsf b_l(g)}{\wp_l(g,gx)}.
```
The nonnegative integrals and the inequality are in $`[0,\infty]`$, with $`0\cdot\infty=0`$ and $`t^0=1`$ for every $`t\in[0,\infty]`$. Each floor weight is finite and strictly positive.

## Proof

Let $`M_r(h)=\lvert k\rvert_r(h,hx)`$ be the [pivot modulus](../definitions/grh_pivot_modulus.md), the integral on the left before squaring when $`r=l`$ and $`h=g`$. We induct on $`\max(\varrho-l,0)`$ with $`l`$ and $`g`$ varying and the other parameters fixed. If this integer is zero, then $`l\ge\varrho`$, so there is no index $`a`$ with $`l\le a<\varrho`$. The cap hypothesis therefore gives $`k(\sigma g,\sigma(gx))=0`$ for every $`\sigma\in H_l`$. By the contrapositive of the fact that [a nonzero pivot modulus gives a nonzero kernel value on the floor subgroup](grh_exists_ne_zero_of_pivot_modulus.md), $`M_l(g)=0`$, which gives the inequality.

Now suppose $`l<\varrho`$ and put $`D=\varepsilon^{s_F} C^{\varrho-(l+1)}`$. Set
```math
u(h)=\frac{\wp_l(h,hx)}{\wp_{l+1}(h,hx)},\qquad
v(\sigma)=\frac{D}{\wp_l(g,gx)}\bigl(\mathsf A_l(\sigma g)+\mathsf b_{l+1}(\sigma g)\bigr).
```
For each $`a<\varrho`$, the set $`U_a=\{(h,c):c\in\mathfrak g_a(h,hx)\}`$ is open. At a point of $`U_a`$, let $`w`$ be a witness and let $`w(c')`$ be $`w`$ with its $`e_a^*`$-coordinate replaced by $`c'`$. This continuous variation leaves all earlier dual coordinates zero. The condition that $`(h'^{-1}w(c'),(h'x)^{-1}w(c'))`$ is a close pair holds on an open neighbourhood of the point, since the close-pair conditions are continuous preimages of the level's open ball. Here multiplication and inversion on $`G`$ are continuous, and matrix-vector multiplication is continuous over the topological ring $`A`$. Throughout that neighbourhood $`w(c')`$ witnesses membership in $`U_a`$.

The spaces $`G`$ and $`A`$ are second countable, since $`A`$ is Polish and $`G`$ inherits its topology from the matrix group, so $`U_a`$ is measurable for the product Borel structure. The additive Haar measure on $`A`$ is $`\sigma`$-finite by local compactness and second countability. The section-integral measurability in [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md), applied to the indicator of $`U_a`$ with a point mass on the parameter space $`G`$, gives measurability of $`V_a(h)`$, and finite products of the powers $`V_a(h)^{s_F}`$ give measurability of the weights. The [positivity and finiteness of all floor weights](grh_floor_weight_ne_zero_and_ne_top.md) apply to this level and the pair $`(h,hx)`$, so the quotient $`u`$ is measurable.

The floor measures are s-finite by [part 1 of the floor-measure result](grh_level_gauge_measure_sfinite_and_right_invariant.md), and their descending convolution is s-finite by [part 6 of the convolution result](grh_big_cell_measurable_and_conv_sfinite.md). The pairing-kernel hypothesis gives joint measurability of $`k`$, so $`(\sigma,h,y)\mapsto k(\sigma h,\sigma y)`$ is jointly measurable by continuity of multiplication. Integration against the upper measure gives a measurable averaged kernel by [part 1 of the parameter-integral result](grh_big_cell_measurable_and_conv_sfinite.md), hence a strongly measurable one because its values lie in $`\mathbb C`$. Composing with $`h\mapsto(h,hx)`$, squaring the norm, and multiplying by the weight gives measurability of $`\mathsf A_l`$. The [joint measurability of the weighted square sum](grh_measurable_weighted_square_sum.md) applies to $`k`$ at index $`l+1`$, and fixing $`x`$ gives measurability of $`\mathsf b_{l+1}`$. Composing both functions with the continuous right translation $`\sigma\mapsto\sigma g`$ and multiplying their sum by the constant gives measurability of $`v`$.

Since $`l<\varrho`$ and $`x`$ is a position, the [uniform floor-mass bound for the quotient of consecutive floor weights](grh_floor_mass_le_floor_weight_div.md) shows that $`u`$ has floor-$`l`$ [mass at most](../definitions/grh_floor_mass_le.md) $`C`$. To apply the pivot estimate for pairing kernels, which bounds the squared pivot modulus by a floor-mass bound times a weighted floor integral, it remains to show that $`\lvert(\mathrm{av}_{\ge l+1}k)(\sigma g,\sigma(gx))\rvert^2\le u(\sigma g)v(\sigma)`$ for every $`\sigma\in H_l`$. Fix such a $`\sigma`$ and write $`h=\sigma g`$. Since [the floor group](grh_mem_unitri_group_of_mem_floor_group.md) $`H_l`$ is contained in $`Q_l`$, $`\sigma`$ belongs to the floor-$`l`$ unitriangular group $`Q_l`$, so the [invariance of the floor weight under left multiplication by the floor unitriangular subgroup](grh_floor_weight_mul_left.md) gives $`\wp_l(h,hx)=\wp_l(g,gx)`$. Cancelling this finite positive weight gives
```math
u(h)v(\sigma)=\frac{D}{\wp_{l+1}(h,hx)}\bigl(\mathsf A_l(h)+\mathsf b_{l+1}(h)\bigr).
```
If $`V_l(h)\le\varepsilon`$, then [the floor weight at a successor index](grh_floor_weight_succ.md) gives $`\wp_{l+1}(h,hx)=\wp_l(h,hx)V_l(h)^{s_F}`$. Since [the gauge parameter is at least one](grh_one_le_lambda.md), $`C\ge1`$, so $`V_l(h)^{s_F}\le \varepsilon^{s_F}\le D`$. Thus
```math
\bigl\lvert(\mathrm{av}_{\ge l+1}k)(h,hx)\bigr\rvert^2
=\frac{V_l(h)^{s_F} \mathsf A_l(h)}{\wp_{l+1}(h,hx)}
\le\frac{D\bigl(\mathsf A_l(h)+\mathsf b_{l+1}(h)\bigr)}{\wp_{l+1}(h,hx)}.
```
If $`V_l(h)>\varepsilon`$, we verify the cap hypothesis at floor $`l+1`$ and base point $`h`$. Take $`\tau\in H_{l+1}`$ with $`k(\tau h,\tau(hx))\ne0`$. The column conditions defining $`H_r`$ give $`H_{l+1}\subseteq H_l`$, so $`\tau\sigma\in H_l`$. Applying the original cap hypothesis to $`\tau\sigma`$ gives $`l\le a<\varrho`$ with $`V_a(\tau h)\le\varepsilon`$. Since $`H_{l+1}\subseteq Q_{l+1}`$, $`\tau`$ belongs to the floor-$`(l+1)`$ unitriangular group. Consequently the [invariance of floor values under left multiplication by the unitriangular subgroup](grh_floor_values_mul.md) at index $`l`$ gives $`V_l(\tau h)=V_l(h)>\varepsilon`$. The witness $`a`$ therefore satisfies $`l+1\le a<\varrho`$, as required. To bound the averaged kernel at floor $`l+1`$, the [successor convolution identity for the upper measure](grh_upper_measure_eq_succ_mconv.md) for $`F`$ writes its averaging measure as the upper measure from floor $`l+2`$ convolved on the right with $`\theta_{l+1}`$. The pairing-kernel integral bound makes the translated kernel absolutely integrable for this convolution and thus for the product of its two s-finite factors after composition with multiplication. Apply [Fubini](../library/folland_real_analysis/assets/lib_fubini_tonelli.md) to the finite summands of the two measures and sum using absolute integrability. This writes the average at $`(h,hx)`$ as the integral against $`\theta_{l+1}`$ of the floor-$`(l+2)`$ average at $`(\tau h,\tau(hx))`$. The [Bochner norm inequality, part 2](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md) then bounds its norm by $`M_{l+1}(h)`$. Squaring and applying the induction hypothesis now give
```math
\bigl\lvert(\mathrm{av}_{\ge l+1}k)(h,hx)\bigr\rvert^2
\le M_{l+1}(h)^2
\le D\frac{\mathsf b_{l+1}(h)}{\wp_{l+1}(h,hx)}
\le\frac{D\bigl(\mathsf A_l(h)+\mathsf b_{l+1}(h)\bigr)}{\wp_{l+1}(h,hx)}.
```
This proves the pointwise bound in both cases, since $`hx=\sigma(gx)`$. The pairing-kernel support condition at floor $`l+1`$ makes the integrand of $`M_l(g)`$ vanish unless $`\sigma g`$ is near at floor $`l+1`$. This region is measurable by [measurability of the near set](grh_measurable_set_is_near.md) for $`F`$ and continuity of right translation. We may also set the integrand to zero off $`H_l`$ by [agreement on the floor subgroup](grh_lintegral_floor_measure_congr.md), since the modified integrand agrees there and both integrals use $`\theta_l`$. On the near region, the modified integrand is bounded by $`\sqrt{u(\sigma g)}\sqrt{v(\sigma)}`$. Cauchy–Schwarz for the restricted measure bounds its squared integral by the product of the integrals of the two measurable factors $`u(\sigma g)`$ and $`v(\sigma)`$. The floor-mass bound gives at most $`C`$ for the first integral, and the second is at most its integral against all of $`\theta_l`$. Pulling the constant out of that nonnegative integral yields
```math
M_l(g)^2\le C\int_G v(\sigma)\,d\theta_l(\sigma)
=CD\frac{\mathsf b_l(g)}{\wp_l(g,gx)}.
```
The equality uses the defining recursion for $`\mathsf b_l`$ and the constant-factor rule for nonnegative integrals, which also applies to an infinite constant with a measurable nonnegative integrand. Finally $`CD=\varepsilon^{s_F} C^{\varrho-l}`$ because $`l<\varrho`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L101-L115)

```lean
/-- Let k satisfy `Level.IsPairingKernel`, x be a position. If every σ in H_l with k(σg, σgx) ≠ 0
has vol 𝔤_a(σg, σgx) ≤ ε for some l < a ≤ ϱ, then (∫|k_{l+1}(σg, σgx)| dθ_l)² ≤ ε^s
Λ^{10⁴(ϱ+1)(ϱ−l)} 𝖻_l(g)/℘_l(g, gx). -/
lemma Gauge.pivotModulus_sq_le_of_capped {k d ε l g} (hK : F.IsPairingKernel j k d) (hx :
  x ∈ F.positions) (hc : ∀ σ ∈ GT l, k (σ * g) (σ * (g * x)) ≠ 0 → ∃ a : Fin _, l ≤ a ∧ volume
  (F.floorValues a (σ * g) x) ≤ ε) : F.pivotModulus l k g (g * x) ^ 2 ≤ ε ^ F.volumeExponent *
  (Γ.Λ ^ (10 ^ 4 * 𝔰.n)) ^ (𝔰.ϱ - l) * (F.weightedSquareSum k x l g / F.floorWeight l g x) := by
  induction' e : _ - l with i ih generalizing l g
  rw [of_not_not (mt exists_ne_zero_of_pivotModulus (by grind))]; simp
  rw [weightedSquareSum, ite_eq_left (by lia), div_eq_mul_inv, ← lintegral_mul_const,
    pow_succ' (_ ^ _), mul_left_comm, mul_assoc, ← lintegral_const_mul] <;> try fun_prop
  lift l to Fin 𝔰.ϱ using
    (by lia); refine hK.pivotModulus_sq_le (Γ.floorMassLe_floorWeight_div l hx) fun σ s ↦ ?_
  by_cases e : volume (F.floorValues l (σ * g) x) ≤
    ε <;> [grw [← e, ← Γ.one_le_Lambda, ← le_self_add (a := F.weightedSquare ..)]; grw
    [hK.enorm_upperPairing_le, ← mul_assoc, ih (fun τ a n ↦ by grind [mul_mem (by grind : τ ∈ _) s,
    floorValues_mul (mem_unitriGroup_of_mem_floorGroup a)]) (by lia)]] <;>
    simp [floorWeight_succ, s, ENNReal.mul_inv, ENNReal.mul_inv_cancel_left] <;> ring_nf <;> simp
```
