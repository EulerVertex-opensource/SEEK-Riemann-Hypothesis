---
type: lemma
title: "Uniform Bessel bounds, absolute convergence of amplitudes, and integrated cutoff error"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_exists_class_unip_mul_mem_boxed_points, grh_tsum_class_cutoff_box_le, grh_lintegral_class_cutoff_mul_prod, grh_enorm_bessel_kernel, grh_terms_over_mul, grh_continuous_bessel_size, lib_tonelli_nonnegative, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon, grh_compact_dual_haar_measure]
uses_definitions: [grh_terms_over, grh_class_cutoff, grh_rat_to_inf, grh_amplitude_abs, grh_bessel_kernel, grh_unip_covolume, grh_in_cut, grh_bessel_fn, grh_filling_is_admissible, grh_haar_u, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_is_cut_pair, grh_bessel_quot_measure, grh_bessel_size, grh_class_unip, grh_boxed_points, grh_filling_2, grh_num_inf_places, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeAbs_lt_top_and_cut_le"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "64-106"
  statement_hash: "c2822ec33da6"
  proof_hash: "948610965ae6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be filling data of shape $`\mathfrak s`$ over $`E`$, satisfying the [admissibility conditions](../definitions/grh_filling_is_admissible.md). Write $`k=|\kappa|`$, $`f=\#\mathrm{Inf}(E)`$, $`b`$ for the scale of $`S`$, and $`\nu=d_{\mathrm{unip}}(S)`$ for the [unipotent covolume](../definitions/grh_unip_covolume.md). Fix $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$.

Write $`G_S(E)`$ for the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic planes, identity on the summand indexed by $`\kappa`$, and entry $`-N`$ on the distinguished line, where $`N`$ is the prime of $`S`$. Let $`G_1`$ be the complex unitary group for the corresponding form with entry $`-1`$ on that line, and put $`G_\infty=\prod_{v\in V_E^\infty}G_1`$. Write $`\gamma_\infty`$ for the tuple of [rescaled archimedean images](../definitions/grh_rat_to_inf.md) of $`\gamma`$ and $`z_\gamma(y)=\gamma_\infty^{-1}y`$. Let $`\mu`$ be the product measure on $`G_\infty`$ of the prescribed local [Cayley-chart Haar measures](../definitions/grh_haar_u.md) $`d\mu_{J_1}`$ on $`G_1`$. Let $`\mathcal C_S`$ be the finite [double-coset set](../definitions/grh_filling_classes.md) for the standard definite unitary group on $`\kappa`$ at the column level, and let $`\beta_d\colon G_\infty\to[0,\infty]`$ be the [archimedean class cutoff](../definitions/grh_class_cutoff.md) for $`d\in\mathcal C_S`$.

For an infinite place $`v`$, let $`I_v`$ be the coordinate set of the local Bessel system and let $`W_{v,\tau}\colon G_1\to\mathbb C^{I_v}`$ be its Bessel function for $`\tau\in\{\mathrm{full},\mathrm{cut}\}`$, with the Euclidean norm on $`\mathbb C^{I_v}`$. Put $`I_S=\prod_v I_v`$ and $`W_{S,\tau}(y)_i=\prod_v W_{v,\tau}(y_v)_{i_v}`$ for $`i\in I_S`$. The [Bessel kernel](../definitions/grh_bessel_kernel.md) $`\mathcal K_{S,\tau}(\gamma,y)`$ belongs to $`\mathbb C^{I_S\times I_S}`$ with its Euclidean norm and has $`(i,j)`$ coordinate $`W_{S,\tau}(y)_i\overline{W_{S,\tau}(z_\gamma(y))_j}`$. The [absolute Bessel amplitude](../definitions/grh_amplitude_abs.md) is the extended nonnegative number

```math
A^{\mathrm{abs}}_{S,\tau}(c,d,\gamma)=\int_{G_\infty}\beta_c(y)\beta_d(z_\gamma(y))\|\mathcal K_{S,\tau}(\gamma,y)\|\,d\mu(y).
```

For every subset $`T\subseteq G_S(E)`$, every $`c\in\mathcal C_S`$, and every $`s`$ in the [residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$, the finite product of general linear groups on the whole-space basis over the residue fields at the chosen places, put $`X_d=T\cap \mathcal T(c,s,d)`$. Here $`\gamma`$ lies in the set $`\mathcal T(c,s,d)`$ of [terms](../definitions/grh_terms_over.md) over $`(c,s,d)`$ if $`h_c^{-1}\gamma_fh_d`$ lies in the finite adelic lattice stabilizer and has reduction $`s`$, with $`\gamma\mapsto\gamma_f`$ the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md) and $`h_c,h_d`$ the prescribed images of the class representatives. Then for every $`c'\in\mathcal C_S`$ there exists a finite nonnegative real number $`M`$ such that for every $`y\in G_\infty`$,

```math
\sum_{\gamma\in X_{c'}}\beta_{c'}(z_\gamma(y))\prod_v\|W_{v,\sigma}((z_\gamma(y))_v)\|\le M.
```

For each such $`c'`$ one also has

```math
\sum_{\gamma\in X_{c'}}A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)<\infty.
```

Moreover,

```math
\sum_{d\in\mathcal C_S}\sum_{\gamma\in X_d}\int_{G_\infty}\beta_c(y)\beta_d(z_\gamma(y))\|\mathcal K_{S,\sigma}(\gamma,y)-\mathcal K_{S,\mathrm{cut}}(\gamma,y)\|\,d\mu(y)
\le \max\!\left(\frac{\nu}{2b^{k^3 f}},0\right).
```

All sums and integrals in these inequalities take values in $`[0,\infty]`$, and the right-hand side is taken in that space. In particular, the last integrand vanishes for $`\sigma=\mathrm{cut}`$.

## Proof

Fix $`T,c,s,\sigma`$. Put $`n=\varrho+1`$ and $`r=k+2\varrho+1`$, the number of frame vectors and the rank of the whole space, respectively. By [discharging the size bounds for a filling datum](grh_of_size_bounds.md), $`b\ge2`$ and $`\nu>0`$. Write $`B=b^{3r^3 f}`$. For each $`v`$, the local Bessel system is a [cut pair](../definitions/grh_is_cut_pair.md); its majorant condition gives a measurable function $`A_v\colon G_1\to[0,\infty]`$ invariant under left multiplication by the local unipotent subgroup, and a finite measure $`m_v`$ on $`G_1`$. With $`C_v(x)=\{t\in G_1: xt\text{ lies in the cut for }b\}`$ and $`d\dot g_{\mathfrak s}`$ the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md), the properties needed are

```math
A_v(x)\le m_v(C_v(x)),\qquad m_v(G_1)\int_{G_1}A_v\,d\dot g_{\mathfrak s}\le b^{2r^3}|I_v|.
```

Here "lies in the cut" is meant in the sense of [lying in the cut](../definitions/grh_in_cut.md).

For either side $`\tau`$, the same majorant gives $`\|W_{v,\tau}(x)\|\le A_v(x)`$ and, whenever $`W_{v,\mathrm{full}}(x)\ne W_{v,\mathrm{cut}}(x)`$, gives $`B\|W_{v,\tau}(x)\|\le A_v(x)`$. The unweighted inequality follows because the coefficient in the majorant condition is either $`1`$ or $`B\ge1`$.

Set $`H(z)=\prod_v A_v(z_v)`$, $`L=\prod_v m_v(G_1)`$, and $`m=\bigotimes_v m_v`$. For $`z\in G_\infty`$ put $`Q(z)=\prod_v C_v(z_v)`$. For fixed $`z_v\in G_1`$, left translation $`t\mapsto z_vt`$ is continuous on $`G_1`$. By [continuity of the Bessel size, part 3](grh_continuous_bessel_size.md), the [Bessel size](../definitions/grh_bessel_size.md) on this complex unitary group is continuous, so $`t\mapsto\lVert z_vt\rVert_{\mathsf S}`$ is continuous. Thus $`C_v(z_v)`$ is its closed sublevel set at $`b^{6n+2}`$ and is Borel, so $`Q(z)`$ is a measurable rectangle. The product measure of $`Q(z)`$ is $`\prod_v m_v(C_v(z_v))`$, so $`H(z)\le m(Q(z))\le L<\infty`$.

Fix $`y,t\in G_\infty`$. On the countable set of pairs $`p=(d,\gamma)`$ with $`\gamma\in X_d`$, put $`w_p=\beta_d(z_\gamma(y))\mathbf 1_{Q(z_\gamma(y))}(t)`$, with the indicator assigning weight zero outside the set. For each $`p`$ with $`w_p\ne0`$, the point $`z_\gamma(y)t`$ lies in the cut at all infinite places. By [the existence of a class-unipotent translate satisfying the box bounds](grh_exists_class_unip_mul_mem_boxed_points.md), choose $`u_p`$ in the [class unipotent group](../definitions/grh_class_unip.md) $`\mathsf U_d(g)`$ such that $`(u_p)_\infty z_\gamma(y)t`$ lies in the set $`G_\infty^{\mathrm{box}}`$ of [boxed archimedean points](../definitions/grh_boxed_points.md). Put $`\delta_p=\gamma`$ and $`\eta_p=\gamma u_p^{-1}`$ on the support, and take $`\eta_p=\gamma`$ elsewhere. The pair $`(d,\delta_p)`$ determines $`p`$. On the support, $`u_p^{-1}`$ is in $`\mathcal T(d,1,d)`$ because membership in the class unipotent subgroup puts its conjugate by $`h_d`$ in the principal level, the kernel of reduction. Thus [multiplication of terms over matching classes](grh_terms_over_mul.md) gives $`\eta_p\in \mathcal T(c,s,d)`$. Also $`\delta_p^{-1}\eta_p=u_p^{-1}\in \mathsf U_d(g)`$ and, since $`\gamma\mapsto\gamma_\infty`$ is a homomorphism,

```math
(\eta_p)_\infty^{-1}(yt)=(u_p)_\infty z_\gamma(y)t\in G_\infty^{\mathrm{box}}.
```

Finally $`w_p\le\beta_d((\delta_p)_\infty^{-1}y)`$. These are the support and injectivity conditions of the [dimension-dependent bound for class-cutoff weights in a frame box](grh_tsum_class_cutoff_box_le.md), applied with box point parameter $`yt`$, cutoff parameter $`y`$, and scalar $`1`$. Use the whole real frame space as its submodule, so the frame-difference condition holds for every pair. This space has dimension $`f n(2r)`$, since it has one complex $`r`$-vector for each frame index at each infinite place. The resulting bound is $`\sum_p w_p\le b^D`$, where $`D=6n^2(2rnf)=12rn^3f`$.

Integrate this bound in $`t`$ against $`m`$. The weights are measurable in $`t`$ by measurability of the rectangles, and the index set is countable because $`\mathcal C_S`$ is finite and $`G_S(E)`$ is countable. The counting measure is therefore $`\sigma`$-finite and $`m`$ is finite. Applying [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) and integrating the constant weight on each rectangle gives

```math
\sum_{d\in\mathcal C_S}\sum_{\gamma\in X_d}\beta_d(z_\gamma(y))H(z_\gamma(y))
\le \sum_{d\in\mathcal C_S}\sum_{\gamma\in X_d}\beta_d(z_\gamma(y))m(Q(z_\gamma(y)))
\le b^D L.
```

For each $`c'`$, its part of the sum is bounded by the same finite number. Replacing $`H(z)`$ by the smaller product $`\prod_v\|W_{v,\sigma}(z_v)\|`$ proves the uniform bound, with $`M`$ the nonnegative real value of $`b^D L`$, which is finite, by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Multiply the bound for the full sum by $`\beta_c(y)H(y)`$ and integrate in $`y`$. Each class cutoff is the product of two measurable factors. The [counting-measure cutoff result](grh_exists_cutoff_class_unip.md) gives the first for the frame-fixing subgroup of the class unipotent group. The primitive-root and admissibility hypotheses give a [box partition for the same class](grh_is_box_partition_epsilon.md), so the chosen second factor has the box-partition properties by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md), including measurability. Continuous left translation preserves measurability for the translated cutoffs and majorants, and the majorant products are finite products of measurable functions. The Gram matrix $`J_1`$ interchanges the vectors of each hyperbolic pair and acts by signs on the middle block, so it is a Hermitian involution. The local measures are therefore $`\sigma`$-finite by [part 6 of the Cayley-chart measure facts](grh_compact_dual_haar_measure.md), and so is their finite product $`\mu`$. [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) applies again with the same countable index set. If

```math
J=\sum_{d\in\mathcal C_S}\sum_{\gamma\in X_d}\int_{G_\infty}\beta_c(y)\beta_d(z_\gamma(y))H(y)H(z_\gamma(y))\,d\mu(y),
```

then $`J\le b^D L\int_{G_\infty}\beta_c(y)H(y)\,d\mu(y)`$. Apply the [factorization of the class-cutoff integral for left-unipotent-invariant weights](grh_lintegral_class_cutoff_mul_prod.md) with the measurable, left-unipotent-invariant functions $`A_v`$. It gives $`\int\beta_c H\,d\mu=\nu\prod_v\int A_v\,d\dot g_{\mathfrak s}`$. All factors are interpreted in $`[0,\infty]`$ with its nonnegative-integral convention $`0\cdot\infty=0`$. Rearranging the finite products and applying the local integral bounds gives

```math
J\le \nu b^D\prod_v\left(m_v(G_1)\int A_v\,d\dot g_{\mathfrak s}\right)
\le \nu b^{D+2r^3f}\prod_v|I_v|
=\nu b^{D+2r^3f}|I_S|<\infty.
```

By the [factorization of the extended norm of the Bessel kernel](grh_enorm_bessel_kernel.md), the kernel norm for either side is the product of the local Bessel norms at $`y`$ and at $`z_\gamma(y)`$. Hence it is at most $`H(y)H(z_\gamma(y))`$. Integrating against the two cutoffs and summing over $`X_{c'}`$ bounds the amplitude sum by $`J`$, proving its finiteness.

Fix $`\gamma,y`$ and write $`z=z_\gamma(y)`$. If the full and cut local functions agree at both $`y_v`$ and $`z_v`$ for every $`v`$, the two kernels agree by their coordinate formula. Otherwise there is a place and an argument, either $`y_v`$ or $`z_v`$, where the local functions differ. At that factor, the majorant contributes the bound $`B^{-1}A_v`$ to the norm product for each side. At the other factors use the unweighted majorant. By the triangle inequality,

```math
\|\mathcal K_{S,\sigma}(\gamma,y)-\mathcal K_{S,\mathrm{cut}}(\gamma,y)\|
\le 2B^{-1}H(y)H(z).
```

This inequality also holds in the agreement case. The summed cutoff error is therefore at most $`2B^{-1}J`$. Using the bound $`|I_S|\le b^{2kf}`$ from the admissibility conditions, its upper bound becomes

```math
2\nu\,b^{(12rn^3-r^3+2k)f}.
```

To estimate the exponent, the requirements on a [filling datum](../definitions/grh_filling_2.md) give $`k\ge1000(2n)^9\ge4n^2+2`$ since $`n\ge1`$. Also $`r-k=2n-1\ge n`$ and $`r\ge k\ge1`$. Since $`r^2+rk+k^2\ge3rk`$, we have

```math
r^3-k^3=(r-k)(r^2+rk+k^2)\ge3rkn\ge12rn^3+6rn\ge12rn^3+2k+2.
```

The same requirements give $`f\ge k\ge1`$. Thus the error is at most $`2\nu b^{-k^3f-2f}\le\nu/(2b^{k^3 f})`$, where the last inequality uses $`b\ge2`$. This nonnegative real upper bound gives the stated inequality in $`[0,\infty]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L64-L106)

```lean
/-- Under `Filling.IsAdmissible`, for the full or cut W and γ over the terms of T over (c, s, c'):
∑β_c'(γ⁻¹y)∏_v‖W_v((γ⁻¹y)_v)‖ is bounded in y, and amplitudes converge absolutely. For fixed
c, s, ∑_{c',γ}∫β_c(y)β_c'(γ⁻¹y)‖kernel − cut kernel‖dy ≤ νb^(−k³f)/2. Here β_c =
`Filling.classCutoff` c and ν = `Filling.unipCovolume`. -/
lemma amplitudeAbs_lt_top_and_cut_le : let X d := T ∩ S.termsOver c s d; (∀ c',
    (∃ M : NNReal, ∀ y, ∑' γ : X c', S.classCutoff c'
    ((S.ratToInf γ)⁻¹ * y) * ∏ v, ‖(S.besselSys v).W σ (((S.ratToInf γ)⁻¹ * y) v)‖ₑ ≤ M) ∧ ∑' γ :
    X c', S.amplitudeAbs c c' γ < ∞) ∧ ∑' (d) (γ : X d), ∫⁻ y, S.classCutoff c y * S.classCutoff d
    ((S.ratToInf γ)⁻¹ * y) * ‖S.besselKernel γ y - S.besselKernel (σ := .cut) γ y‖ₑ ≤
    .ofReal (S.unipCovolume * (S.b ^ (𝔰.k ^ 3 * numInfPlaces E))⁻¹ / 2) := S.of_size_bounds <| by
  intros; rename_i X; obtain ⟨⟨r, k⟩, f⟩ := S.pow_le_k.dest, S.k_le_f
  choose A m hm hU hW hA _ l using (S.besselSys · |>.tail.exists_majorant)
  let Q (z : InfinitePlace E → 𝔰.G₁) := Set.univ.pi fun v ↦ {g | InCut (z v * g) S.b}
  have R {z} : MeasurableSet (Q z) := .univ_pi (by measurability)
  choose! u a b using fun {d z g} (h : (Q z).indicator (fun _ ↦ S.classCutoff d z * 1) g ≠ 0) ↦
    exists_classUnip_mul_mem_boxedPoints d (Set.mem_of_indicator_ne_zero h · ⟨⟩)
  have n y := lintegral_mono (μ := .pi m) fun g ↦ tsum_classCutoff_box_le (V := ⊤) (y' :=
    y) Sigma.subtype_ext (fun (p : Σ d, X d) h ↦ ⟨.mul p.2.2.2 (.inv (a h).2), by simp [a h], by
    simpa using! b h, Set.indicator_le_self _ _ g⟩) (by simp)
  simp (disch := fun_prop (disch := tauto)) only [Q, pi_pi, mul_one, lintegral_const,
    lintegral_indicator_const R, lintegral_tsum, ENNReal.tsum_sigma'] at n
  have o {n} := one_le_ofReal.2 (one_le_pow₀ (n := n) ‹_›)
  grw [← hA] at n
  have e τ (y : _ → _) := prod_mono' fun v ↦ hW v τ (y v)
  simp [↓prod_mul_distrib, prod_ite] at e
  have h1 := lintegral_mono (μ := volume) fun y ↦
    mul_le_mul_right (n y) (S.classCutoff c y * ∏ v, A v (y v))
  simp (disch := fun_prop) only [← ENNReal.tsum_mul_left, lintegral_tsum, lintegral_mul_const,
    mul_mul_mul_comm _ _ (classCutoff ..), lintegral_classCutoff_mul_prod _ hU, pi_univ] at h1
  grw [mul_comm, mul_mul_mul_comm, ← prod_mul_distrib, l, prod_mul_distrib, prod_const,
    ← Nat.cast_prod, ← Fintype.card_pi] at h1
  have p γ y := have q τ := mul_le_mul' (e τ y) (e τ ((S.ratToInf γ)⁻¹ * y))
    (mul_le_iff_le_inv (one_pos.trans_le o).ne' ofReal_ne_top).1 ((add_le_add (q σ)
    (q .cut)).trans' (byCases (by
    simp_rw [mul_mul_mul_comm _ (univ.prod _), ← mul_add, ← enorm_besselKernel]
    grw [← pow_add, ← enorm_sub_le, ← le_self_pow o ·])
      (by cases σ <;> simp +contextual [besselKernel, besselFn])))
  use fun c' ↦ ?_, ?_; grw [← ENNReal.le_tsum c', ← le_mul_of_one_le_left' (one_le_pow₀ o)] at *
  simp_rw [amplitudeAbs, enorm_besselKernel]; grw [e, e, e, n, h1]
  use ⟨_, fun _ ↦ (coe_toNNReal ?_).ge⟩ <;> finiteness
  grw [p]; simp (disch := finiteness) only [mul_left_comm _ (_⁻¹ * _), ← two_mul,
    ← mul_assoc _⁻¹, lintegral_const_mul', ENNReal.tsum_mul_left]
  grw [h1]
  simp (disch := finiteness) [le_ofReal_iff_toReal_le, field, -Fintype.card_pi]
  grw [IsAdmissible.card_besselCoord_le, ‹2 ≤ S.b›]
  simp [← pow_mul, ← pow_add, ← k]
  gcongr; lia
```
