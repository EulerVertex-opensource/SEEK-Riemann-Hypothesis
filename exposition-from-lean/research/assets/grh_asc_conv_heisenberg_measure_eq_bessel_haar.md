---
type: lemma
title: "The ascending convolution of complex Heisenberg floor measures equals Bessel Haar measure"
status: draft
source:
  kind: note
depends_on: [grh_ae_asc_conv_mem_unipotent_below, grh_unipotent_below_le_bessel_u, grh_measure_preserving_free_entries_bessel_haar, grh_unipotent_below_eq_bessel_u, grh_asc_conv_heisenberg_measure_invariant, grh_lintegral_free_gaussian_asc_conv, lib_lebesgue_linear_change_of_variables, lib_gaussian_integral_complex_symmetric, grh_is_unimodular_haar_of_free_entries, grh_mem_bessel_u, grh_bessel_s_le_normalizer_bessel_u, grh_injective_free_entries_bessel_u, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_asc_conv, grh_heisenberg_measure, grh_bessel_haar, grh_free_gaussian, grh_place_2, grh_has_gaussian_integral, grh_bessel_u, grh_heisenberg_elem, grh_lift_unitri, grh_unipotent_params, grh_unipotent_of, grh_free_entries, grh_is_free_entry, grh_formalization_conventions, grh_wave, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ascConv_heisenbergMeasure_eq_besselHaar"
  module: "Lib.DiscreteSeries.Bruhat.ComplexFloorMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean"
  lines: "39-52"
  statement_hash: "46262bbb0468"
  proof_hash: "41208784a9b3"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be any shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Use the ordered blocks $`e_0,\ldots,e_{\varrho-1}`$, $`X_0\oplus\mathbb C z`$, and $`e_{\varrho-1}^*,\ldots,e_0^*`$, where $`X_0=\mathbb C^\kappa`$. Let $`G_1`$ be the complex unitary group for the Hermitian Gram matrix $`J_1`$ that pairs each $`e_a`$ with $`e_a^*`$, is the identity on $`X_0`$, and has entry $`-1`$ at $`z`$. Let $`\mathsf U\subseteq G_1`$ be its [block unitriangular subgroup](../definitions/grh_bessel_u.md), the block upper triangular matrices with identity diagonal blocks for this ordering, and let $`\iota\colon\mathsf U\hookrightarrow G_1`$ be the inclusion.

For $`0\le a<\varrho`$, let $`\eta_a`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md), the pushforward of $`dv\,d\beta`$ under the complex floor-$`a`$ Eichler parametrization $`(v,\beta)\mapsto\nu_a(v,\beta)`$ by the [Heisenberg element](../definitions/grh_heisenberg_elem.md). Here $`v`$ ranges over the complex coordinate space indexed by the middle block and by $`e_b,e_b^*`$ with $`b>a`$, with product Lebesgue measure $`dv`$. The parameter $`\beta`$ ranges over $`i\mathbb R`$ with the image of real Lebesgue measure under $`t\mapsto it`$. The parametrization uses trace-one parameter $`1/2`$ and sends $`e_a^*`$ to $`e_a^*+v+(\beta-\tfrac12 v^*J_1v)e_a`$. The floor measure is $`\delta_1`$ for $`a\ge\varrho`$.

Write $`du_{\mathfrak s}`$ for the [pushforward measure on the Bessel unipotent subgroup](../definitions/grh_bessel_haar.md) $`\mathsf U`$. This is the image of $`dx\otimes du^0_{\mathfrak s}`$ under $`(x,u)\mapsto u\mathrm{lift}(x)`$, where $`\mathrm{lift}`$ is the [lift of an upper unitriangular matrix](../definitions/grh_lift_unitri.md), $`x`$ ranges over the strictly upper triangular complex entries of a unitriangular matrix of size $`\varrho+1`$, and $`dx`$ is product Lebesgue measure on those entries. The measure $`du^0_{\mathfrak s}`$ is the image of volume on the [parameter space](../definitions/grh_unipotent_params.md) $`\mathbb C^{\varrho\times\kappa}\times\mathbb R^{\varrho\times\varrho}`$ under the [unipotent isometry](../definitions/grh_unipotent_of.md) $`(a,b)\mapsto u(a,b)`$, on the subgroup of $`\mathsf U`$ fixing every vector of the frame $`(e_0,\ldots,e_{\varrho-1},z)`$.

Then, as Borel measures on $`G_1`$,
```math
\eta_0\ast_m\cdots\ast_m\eta_{\varrho-1}=\iota_*(du_{\mathfrak s}).
```
The [ascending convolution](../definitions/grh_asc_conv.md) is defined by the recursion $`\alpha_0=\delta_1`$ and $`\alpha_{a+1}=\alpha_a\ast_m\eta_a`$. In particular, the convolution for $`\varrho=0`$ is $`\delta_1`$.

## Proof

Equip $`\mathbb C`$ with its usual locally compact Polish ring topology, continuous conjugation, and planar Lebesgue measure as Borel additive Haar measure. For the [place structure](../definitions/grh_place_2.md), take the trace-one element $`\tau=1/2`$ and the skew unit $`\delta=\mathrm i/2`$. The skew measure in the statement is additive Haar because $`t\mapsto\mathrm i t`$ is a continuous additive isomorphism from $`\mathbb R`$ to the skew line with inverse $`\mathrm{Im}`$. The split chart $`(s,t)\mapsto\tau\delta^{-1}s+t`$ sends $`(\mathrm i u,\mathrm i v)`$ to $`u+\mathrm i v`$, carrying the product of the two skew Haar measures to planar Lebesgue measure.

The modulus $`m(w)=|w|^2`$ is a continuous multiplicative map with $`m(1)=1`$, invariant under conjugation and sign. For a complex matrix $`M`$ with nonzero determinant, the real determinant is $`|\det_{\mathbb C}M|^2`$, since complexifying the underlying real map gives the blocks $`M`$ and $`\bar M`$. By [linear change of variables, part 2](../library/folland_real_analysis/assets/lib_lebesgue_linear_change_of_variables.md), the pushforward of coordinate Lebesgue measure by $`x\mapsto Mx`$ therefore scales it by $`m(\det_{\mathbb C}M)^{-1}`$. The units are conull since only the origin is excluded. The real function $`g(w)=|w|^{-1}`$, with $`g(0)=0`$ by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md), is locally integrable because the radial area factor cancels its order-one singularity in the plane. It satisfies $`|g(w)|^2=m(w)^{-1}`$ on units.

Use the continuous unitary additive [character](../definitions/grh_wave.md) $`\psi(w)=\exp(w-\bar w)`$ and the continuous nonnegative kernel $`G(v)=\exp(-|v|^2)`$, with $`G(0)=1`$. The [Gaussian integral](../library/folland_harmonic_phase_space/assets/lib_gaussian_integral_complex_symmetric.md) with positive definite matrix $`I_2/\pi`$ and real frequency $`(-\mathrm{Im}w,\mathrm{Re}w)/\pi`$ gives
```math
\int_{\mathbb C}G(v)\psi(\bar v w)\,dv=\pi e^{-|w|^2}.
```
At $`w=0`$ this gives $`\int_{\mathbb C}G(v)\,dv=\pi`$, so $`G`$ is integrable and the integral of the absolute value of its transform is $`\pi^2`$, the required bound.

These choices give exactly the floor measures in the statement, since they use the same trace-one element and coordinate and skew measures. The blocks of $`J_1`$ give $`J_1^*=J_1`$ and $`J_1^2=I`$, so the form is Hermitian and invertible. Write $`\alpha=\alpha_{\varrho}`$ and identify $`\mathsf U`$ with its image in $`G_1`$ when writing group products. By [almost-everywhere membership in the unipotent subgroup](grh_ae_asc_conv_mem_unipotent_below.md), $`\alpha`$-almost every $`x`$ lies in the subgroup below floor $`\varrho`$, hence belongs to $`\mathsf U`$ by [inclusion in the Bessel unipotent subgroup](grh_unipotent_below_le_bessel_u.md). By [the equality of the floor-defined and Bessel unipotent subgroups](grh_unipotent_below_eq_bessel_u.md) at depth $`\varrho`$, every $`s\in\mathsf U`$ also lies in the subgroup below that floor. Thus [the two-sided invariance of ascending Heisenberg convolutions](grh_asc_conv_heisenberg_measure_invariant.md) at the same depth gives $`\alpha\ast_m\delta_s=\alpha`$. Integrating against right convolution by this Dirac measure gives
```math
\int_{G_1} f(xs)\,d\alpha(x)=\int_{G_1} f\,d\alpha
```
for every $`s\in\mathsf U`$ and every nonnegative Borel $`f\colon G_1\to[0,\infty]`$.

Apply the [free-entry Haar criterion](grh_is_unimodular_haar_of_free_entries.md) to the subgroup $`\mathsf U\le\mathsf U`$ and the measure $`du_{\mathfrak s}`$. By the [entrywise membership criterion](grh_mem_bessel_u.md), the prescribed identity entries have $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, where $`\mathrm{lev}`$ is the [level function](../definitions/grh_fi_level.md). In row $`e_a`$, the free columns are exactly those with $`a<\mathrm{lev}(j)<2\varrho-a`$, as required: these are the middle indices and $`e_b,e_b^*`$ for $`b>a`$. The [Bessel subgroup normalizes](grh_bessel_s_le_normalizer_bessel_u.md) $`\mathsf U`$. On this same subgroup, the free-coordinate map is [injective](grh_injective_free_entries_bessel_u.md) and [carries the stated coordinate pushforward measure to product Lebesgue measure](grh_measure_preserving_free_entries_bessel_haar.md). The criterion gives left invariance and $`\sigma`$-finiteness of $`du_{\mathfrak s}`$. For the complex place and Hermitian invertible form above, [parts 3 and 7 of the Bruhat measure results](grh_big_cell_measurable_and_conv_sfinite.md) give s-finiteness of the floor measures and then of their ascending convolution.

For each $`b<\varrho`$, let $`I_b`$ consist of all indices of the middle block and the indices $`e_a,e_a^*`$ with $`a>b`$. These are exactly the indices of floor greater than $`b`$. The matrix-vector product in the definition of the [free Gaussian](../definitions/grh_free_gaussian.md) $`\mathcal G_\varrho`$ selects column $`e_b^*`$, so
```math
\mathcal G_\varrho(g)=\exp\!\left(-\pi\sum_{b<\varrho}\left[\sum_{i\in I_b}|g_{i,e_b^*}|^2+(\mathrm{Im}g_{e_b,e_b^*})^2\right]\right).
```
[The normalization of the free Gaussian under ascending Heisenberg convolution](grh_lintegral_free_gaussian_asc_conv.md), applied with $`l=\varrho`$, gives $`\int_{G_1}\mathcal G_\varrho\,d\alpha=1`$. We next show that $`\int_{\mathsf U}\mathcal G_\varrho(z^{-1})\,du_{\mathfrak s}(z)=1`$ as well.

Let $`\sigma`$ exchange $`e_b`$ with $`e_b^*`$ for every $`b`$ and fix the middle indices. Write $`\epsilon_i=-1`$ for the middle index corresponding to the vector $`z`$ of the Hermitian space and $`\epsilon_i=1`$ for every other index. Then $`J_1`$ sends the basis vector at $`i`$ to $`\epsilon_i`$ times the basis vector at $`\sigma(i)`$. Since $`J_1^2=1`$, the inverse formula for a unitary group with an involutive form matrix gives the inverse of a unitary matrix $`y`$ as $`J_1y^*J_1`$. In particular,
```math
(y^{-1})_{i,e_b^*}=\epsilon_i\,\overline{y_{e_b,\sigma(i)}}.
```
The map $`\sigma`$ permutes $`I_b`$, and the signs and conjugation preserve the squared absolute values. At $`i=e_b`$, the formula gives $`(y^{-1})_{e_b,e_b^*}=\overline{y_{e_b,e_b^*}}`$, so the squared imaginary part is preserved too. Consequently $`\mathcal G_\varrho(y^{-1})`$ is the Gaussian in the [free-entry coordinates](../definitions/grh_free_entries.md) $`\mathrm{ent}_p(y)`$, where $`p(a,i)`$ says that $`(a,i)`$ is a [free position](../definitions/grh_is_free_entry.md). In row $`e_b`$ its complex coordinates are precisely $`y_{e_b,i}`$ for $`i\in I_b`$, and its real coordinate is $`\mathrm{Im}y_{e_b,e_b^*}`$. By [the pushforward](grh_measure_preserving_free_entries_bessel_haar.md) of $`du_{\mathfrak s}`$ under the free coordinates, those coordinates push $`du_{\mathfrak s}`$ forward to product Lebesgue measure. The Gaussian factors over the coordinates, with each real factor $`\exp(-\pi t^2)`$ and each complex factor $`\exp(-\pi|w|^2)`$ having integral $`1`$. These values follow from the [Gaussian integral](../library/folland_harmonic_phase_space/assets/lib_gaussian_integral_complex_symmetric.md) at zero frequency with the identity matrix in real dimensions one and two, and Tonelli gives the finite product normalization. An empty product also has integral $`1`$ on the one-point coordinate space. This proves the asserted normalization for $`du_{\mathfrak s}`$.

Fix a nonnegative Borel function $`f`$ on $`G_1`$. The function $`(y,x)\mapsto \mathcal G_\varrho(y^{-1}x)f(y)`$ on $`\mathsf U\times G_1`$ is jointly measurable, since the group operations and $`\mathcal G_\varrho`$ are continuous and $`f`$ is measurable. Its nonnegative iterated integrals can therefore be interchanged by Tonelli's theorem for the s-finite measures above. Consider
```math
D=\int_{\mathsf U}\int_{G_1} \mathcal G_\varrho(y^{-1}x)f(y)\,d\alpha(x)\,du_{\mathfrak s}(y).
```
For each $`y\in\mathsf U`$, left translation by $`y^{-1}`$ preserves $`\alpha`$, by $`\delta_{y^{-1}}\ast_m\alpha=\alpha`$ from [the two-sided invariance](grh_asc_conv_heisenberg_measure_invariant.md) and integration against left convolution by a Dirac measure. The inner integral is therefore $`f(y)\int \mathcal G_\varrho\,d\alpha=f(y)`$. Hence $`D=\int_{G_1}f\,d(\iota_*(du_{\mathfrak s}))`$ by the pushforward formula.

Swap the integrals. For $`\alpha`$-almost every $`x`$ we have $`x\in\mathsf U`$, so we can substitute $`y=xu`$ in the $`du_{\mathfrak s}`$ integral by left invariance. Then $`(xu)^{-1}x=u^{-1}`$. Using this equality under the outer integral and swapping once more gives
```math
\begin{aligned}
D&=\int_{G_1}\int_{\mathsf U}\mathcal G_\varrho(u^{-1})f(xu)\,du_{\mathfrak s}(u)\,d\alpha(x)\\
 &=\int_{\mathsf U}\mathcal G_\varrho(u^{-1})\left(\int_{G_1}f(xu)\,d\alpha(x)\right)du_{\mathfrak s}(u)\\
 &=\left(\int_{\mathsf U}\mathcal G_\varrho(u^{-1})\,du_{\mathfrak s}(u)\right)\int_{G_1}f\,d\alpha
 =\int_{G_1}f\,d\alpha.
\end{aligned}
```
The last line uses right translation invariance of $`\alpha`$ and the normalization for $`du_{\mathfrak s}`$. Thus the two measures have the same nonnegative integral against every nonnegative Borel $`f`$. Taking the indicators of Borel sets proves the measure equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean#L39-L52)

```lean
/-- The measure `Shape.besselHaar` on 𝖴, viewed on G₁, equals the convolution η₀∗⋯∗η_{ϱ−1} of the
measures of the floors.

Known result: Isotropic flags in unitary groups: Heisenberg radicals, big Bruhat cell, Haar
measure. -/
lemma ascConv_heisenbergMeasure_eq_besselHaar : ascConv Place.heisenbergMeasure 𝔰.ϱ =
  𝔰.besselHaar.map .val := ext_of_lintegral _ fun f hf ↦ by
  trans ∫⁻ y, ∫⁻ x,
    freeGaussian 𝔰.ϱ (y⁻¹.1 * x) * f y ∂ascConv complexPlace.heisenbergMeasure 𝔰.ϱ ∂𝔰.besselHaar
  rw [eq_comm, lintegral_lintegral_swap, lintegral_congr_of_ae_imp ae_ascConv_mem_unipotentBelow
    (lintegral_mul_left_eq_self _ ⟨·, unipotentBelow_le_besselU ·⟩ |>.symm.trans (by aesop)),
    lintegral_lintegral_swap, lintegral_congr fun y ↦ ?_, lintegral_mul_const,
    measurePreserving_freeEntries_besselHaar.lintegral_comp, lintegral_gaussian_eq_one, one_mul]
  all_goals first | fun_prop | simp (disch := first | fun_prop | simp [unipotentBelow_eq_besselU]) [
    lintegral_mul_const, ← lintegral_mconv_dirac, ← lintegral_dirac_mconv, lintegral_map,
    ascConv_heisenbergMeasure_invariant, lintegral_freeGaussian_ascConv]
  erw [freeGaussian, U.coe_inv IsHermInvolution.mul_self,
    ← sum_toFinset_eq_subtype _ (‖y.1.1.1.toRows₁ · ·‖ ^ 2).uncurry]
  simp [sum_filter, sum_prod_type, splitGram, middleGram, mul_apply]; ring
```
