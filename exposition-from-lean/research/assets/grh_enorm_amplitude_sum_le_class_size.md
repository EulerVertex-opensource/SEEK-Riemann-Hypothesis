---
type: lemma
title: "Double-coset bound for the cut Bessel amplitude sum"
status: draft
source:
  kind: note
depends_on: [grh_amplitude_sum_eq_zero_of_not_agrees, grh_frame_disc_frame_gram_bessel_u_mul, grh_leading_minor_frame_gram_bessel_u_mul, grh_amplitude_sum_split, grh_enorm_amplitude_le, grh_enorm_amplitude_sum_le_class_size_top, grh_tsum_amplitude_abs_class_le, grh_terms_over_mul, grh_amplitude_abs_sq_le, grh_summable_amplitude, grh_rat_to_inf_mem_bessel_u0, grh_mul_mem_boxed_points_iff]
uses_definitions: [grh_filling_is_stable, grh_filling_has_level, grh_amplitude_sum, grh_terms_over, grh_agrees, grh_is_near_rep, grh_unip_covolume, grh_class_size, grh_class_gauge, grh_minor_norm, grh_term_disc_norm, grh_x_rows_index, grh_term_disc, grh_class_unip0, grh_schur_integral, grh_schur_weight, grh_box_cutoff, grh_filling_is_near, grh_filling_is_admissible, grh_has_common_flag_vector, grh_filling_classes, grh_bessel_index, grh_rat_to_fin, grh_unipotent_char, grh_rat_to_inf, grh_boxed_points, grh_frame_box, grh_in_cut, grh_bessel_fn, grh_class_cutoff, grh_amplitude, grh_tail_scale, grh_count_weight, grh_main_energy, grh_bessel_energy, grh_amplitude_abs, grh_num_inf_places, grh_bessel_u, grh_filling_g_fin, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.enorm_amplitudeSum_le_classSize"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "368-394"
  statement_hash: "636b828b009f"
  proof_hash: "8efe5109ae56"
---

## Statement

Let $`E`$ be a CM number field with a chosen embedding $`\Phi_v\colon E\to\mathbb C`$ inducing each infinite place $`v`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$. Let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) filling datum of this shape over $`E`$. Put $`k=|\kappa|`$, let $`f=\#\mathrm{Inf}(E)`$ be the number of infinite places of $`E`$, and write $`N`$ for the prime of $`S`$ and $`g=g_0g_1`$ for the product of the two level primes.

Write $`G_S(E)`$ for the rational unitary group of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Write $`\mathsf U(E)`$ for its [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) and $`\mathsf U^0(E)`$ for the subgroup of $`\mathsf U(E)`$ fixing the frame $`(e_1,\ldots,e_\varrho,z)`$ pointwise. Let $`T\subseteq G_S(E)`$ be [stable](../definitions/grh_filling_is_stable.md), meaning that for all $`u,u'\in \mathsf U(E)`$ and $`\gamma\in G_S(E)`$, one has $`u^{-1}\gamma u'\in T`$ if and only if $`\gamma\in T`$. Fix $`j\in\{0,\ldots,\varrho+1\}`$ and suppose every $`\gamma\in T`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. Here $`Z(\gamma)=(h(f_a,\gamma f_b))_{a,b}`$ is the matrix of frame products, $`D_l(\gamma)`$ is its leading principal minor of size $`l`$ with $`D_0=1`$, and the [term discriminant](../definitions/grh_term_disc.md) is

```math
\mathfrak d_S(\gamma)=D_{\varrho+1}(\gamma)\overline{D_{\varrho+1}(\gamma)}-N^2D_{\varrho}(\gamma)\overline{D_{\varrho}(\gamma)}.
```

Having level $`j`$ means that $`\gamma`$ is in normal form at $`j`$, that $`D_j(\gamma)\ne0`$, and that $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$. Normal form means that there is a single $`\lambda\in E`$ with $`\lambda\bar\lambda=1`$ such that for every frame index $`a\in\{0,\ldots,\varrho\}`$ with $`j\le a`$, $`\gamma`$ [has a common flag vector](../definitions/grh_has_common_flag_vector.md) at $`a`$ with coefficients $`(\lambda,1)`$.

For $`c,c'\in \mathcal C_S`$, the [double-coset class set](../definitions/grh_filling_classes.md) of the standard definite unitary space on $`\kappa`$ at the column level $`K_c`$ of $`S`$, let $`h_c,h_{c'}`$ be the finite adelic images of the chosen class representatives. Let $`K^{\mathrm{lat}}`$ be the integral lattice stabilizer in the [finite adelic unitary group in the lattice basis](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$, and let $`K(g)`$ be the kernel of its reduction in $`G^{\mathrm{lat}}_f`$. The reduction group is

```math
\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w),
```

where $`\mathcal P_i`$ is the set of places chosen by $`S`$ over the $`i`$th level prime $`g_i`$, $`I_{\mathrm{Bessel}}`$ is the [Bessel basis index set](../definitions/grh_bessel_index.md) of $`\mathfrak s`$, and $`k_w`$ is the residue field at $`w`$. For $`s\in \mathsf G_S`$, let $`\mathcal T(c,s,c')`$ be the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$: the $`\gamma\in G_S(E)`$ for which $`p(\gamma)=h_c^{-1}\gamma_f h_{c'}`$ belongs to $`K^{\mathrm{lat}}`$ and reduces to $`s`$, where $`\gamma_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`\gamma`$. We say that $`s`$ [agrees](../definitions/grh_agrees.md) with the [unipotent character](../definitions/grh_unipotent_char.md) $`\chi_S`$ if every pair $`u,u'\in K^{\mathrm{lat}}`$ whose underlying matrices are in the finite adelic Bessel unipotent subgroup and satisfy $`\mathrm{red}(u)s=s\,\mathrm{red}(u')`$ have $`\chi_S(u)=\chi_S(u')`$. The [frame-fixing class unipotent group](../definitions/grh_class_unip0.md) is

```math
\mathsf U^0_c(g)=\{u\in \mathsf U^0(E):h_c^{-1}u_fh_c\in K(g)\}.
```

An element $`\gamma`$ is [near](../definitions/grh_filling_is_near.md) if some $`y`$ in the archimedean product $`G_\infty=\prod_{v\mid\infty}G_1`$, where $`G_1`$ is the complex unitary group of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$, has both $`y`$ and $`\gamma_\infty^{-1}y`$ in $`G_\infty^{\mathrm{box}}`$, where $`\gamma_\infty`$ is the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$ and $`G_\infty^{\mathrm{box}}`$ is the set of [boxed archimedean points](../definitions/grh_boxed_points.md). This is the set where each $`y_v`$ belongs to the [frame box](../definitions/grh_frame_box.md) $`\mathrm{Box}(b^{2n^2})`$, with $`n=\varrho+1`$ and $`b`$ the scale of $`S`$, and [lies in the cut](../definitions/grh_in_cut.md) for $`b`$. When $`s`$ agrees with $`\chi_S`$, let $`R(c,s,c')`$ be the set of [near representatives](../definitions/grh_is_near_rep.md) for $`(c,c')`$ in $`T\cap\mathcal T(c,s,c')`$, meaning those $`\gamma`$ that are near and are the chosen representatives of their double cosets $`\mathsf U^0_c(g)\,\gamma\,\mathsf U^0_{c'}(g)`$. When $`s`$ fails to agree, let $`R(c,s,c')`$ be empty.

Use the cut Bessel functions throughout. Write $`I=\prod_{v\mid\infty}I_v`$, where $`I_v`$ is the coordinate set of the local Bessel system $`S_v`$, let $`W=W_{S,\mathrm{cut}}`$ be the cut [product of local Bessel coordinates](../definitions/grh_bessel_fn.md) on $`G_\infty`$, and let $`\beta_c`$ be the [archimedean class cutoff](../definitions/grh_class_cutoff.md). For $`y'=\gamma_\infty^{-1}y`$, the [amplitude](../definitions/grh_amplitude.md) and the [amplitude sum](../definitions/grh_amplitude_sum.md) are

```math
A_{S,\mathrm{cut}}(c,c',\gamma)=\int_{G_\infty}(\beta_c(y)\beta_{c'}(y'))_{\mathbb R}\,\bigl(W_i(y)\overline{W_l(y')}\bigr)_{(i,l)\in I\times I}\,dy,
\qquad A_{S,\mathrm{cut},T}(c,s,c')=\sum_{\gamma\in T\cap \mathcal T(c,s,c')}A_{S,\mathrm{cut}}(c,c',\gamma).
```

The integral uses the prescribed product Haar measure and takes values in the Euclidean space $`\mathbb C^{I\times I}`$. The real conversion, Bochner integral, and unconditional vector sum use items 18, 16, and 17, respectively, of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Write

```math
D(\gamma)=\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v=\prod_{v\mid\infty}|\Phi_v(\mathfrak d_S(\gamma))|,
\qquad m_j(\gamma)=\frac{|\mathrm{N}_{E/\mathbb Q}(D_j(\gamma))|}{N^{2\max(j-\varrho,0)f}},
```

the [product of the archimedean absolute values of the term discriminant](../definitions/grh_term_disc_norm.md) and the [normalized minor norm](../definitions/grh_minor_norm.md).

For $`p\in G^{\mathrm{lat}}_f`$, let $`i_j(p)`$ be the [row-span index](../definitions/grh_x_rows_index.md): the additive index, in the span of the componentwise conjugates of the first $`\varrho`$ rows of the lattice-basis frame Gram matrix of $`p`$, of the span of the conjugates of its first $`\min(j,\varrho)`$ rows. Both spans are over the ring of finite adeles integral at every finite place. The index is the natural-number cardinality of the quotient, by item 13 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The [class gauge](../definitions/grh_class_gauge.md) and [class size](../definitions/grh_class_size.md) are

```math
\mathfrak d^{*}_j(c,c',\gamma)=\frac{\max\{D(\gamma),N^f m_j(\gamma)\}}{i_j(p(\gamma))\,i_j(p(\gamma)^{-1})},
\qquad \mathrm{size}_j(x)=\tau^2\sqrt{\frac{B_j}{M_0 g^{2\min(\varrho,j)kf}x^{k+1}}},
```

where $`\tau=\tau_S`$ is the [tail scale](../definitions/grh_tail_scale.md), $`M_0`$ is the [counting weight](../definitions/grh_count_weight.md) at index $`0`$, and $`B_j=d_{\mathrm{main}}`$, the [main energy](../definitions/grh_main_energy.md), for $`j>\varrho`$, while $`B_j=\bigl(\tau^{13}/(\tau^{32})^j\bigr)d_1`$ for $`j\le\varrho`$, with $`d_1`$ the [Bessel energy](../definitions/grh_bessel_energy.md). The real divisions and the square root use items 2 and 5 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Let $`d_{\mathrm{unip}}(S)`$ be the [unipotent covolume](../definitions/grh_unip_covolume.md).

Then for every $`c\in \mathcal C_S`$, $`s\in \mathsf G_S`$ and $`c'\in \mathcal C_S`$, in that order,

```math
\bigl\|A_{S,\mathrm{cut},T}(c,s,c')\bigr\|_{[0,\infty]}\le \sum_{\gamma\in R(c,s,c')}\max\{0,d_{\mathrm{unip}}(S)\mathrm{size}_j(\mathfrak d^{*}_j(c,c',\gamma))\}.
```

The norm is the Euclidean norm viewed in $`[0,\infty]`$. The sum on the right is the extended nonnegative sum, including the value $`+\infty`$.

## Proof

Fix $`c,s,c'`$. If $`s`$ fails to agree with $`\chi_S`$, [the vanishing of the amplitude sum when the unipotent characters disagree](grh_amplitude_sum_eq_zero_of_not_agrees.md) applies by stability of $`T`$ and gives $`A_{S,\mathrm{cut},T}(c,s,c')=0`$. The set $`R(c,s,c')`$ is empty in this case. Henceforth suppose that $`s`$ agrees with $`\chi_S`$.

Split $`T`$ into

```math
T_1=\{\gamma\in T:N^f m_j(\gamma)< D(\gamma)\},\qquad T_0=T\setminus T_1.
```

The [invariance of the leading frame Gram minors](grh_leading_minor_frame_gram_bessel_u_mul.md) and the [invariance of the frame discriminant](grh_frame_disc_frame_gram_bessel_u_mul.md) under left and right Bessel unipotent multiplication preserve $`D_j(\gamma)`$ and $`\mathfrak d_S(\gamma)`$ under $`\gamma\mapsto u^{-1}\gamma u'`$ for $`u,u'\in \mathsf U(E)`$. Thus they preserve both sides of the strict inequality defining $`T_1`$. Together with stability of $`T`$, this proves stability of both $`T_0`$ and $`T_1`$. The primitive root assumption and admissibility of $`S`$ give [summability of the cut amplitudes over the reduction fiber](grh_summable_amplitude.md) for each of $`T_0`$ and $`T_1`$. By [the splitting of an amplitude sum over a subset and its complement](grh_amplitude_sum_split.md) and the triangle inequality,

```math
\|A_{S,\mathrm{cut},T}(c,s,c')\|_{[0,\infty]}\le \|A_{S,\mathrm{cut},T_0}(c,s,c')\|_{[0,\infty]}+\|A_{S,\mathrm{cut},T_1}(c,s,c')\|_{[0,\infty]}.
```

For $`i=0,1`$, write $`P_i=T_i\cap \mathcal T(c,s,c')`$ and $`R_i=T_i\cap R(c,s,c')`$. Put $`F(\gamma)=\max\{0,d_{\mathrm{unip}}(S)\mathrm{size}_j(\mathfrak d^{*}_j(c,c',\gamma))\}`$.

Every $`\gamma\in T_1`$ has $`\mathfrak d_S(\gamma)\ne0`$. Indeed, $`m_j(\gamma)\ge0`$ since its numerator is an absolute value and $`N`$ is positive. If $`\mathfrak d_S(\gamma)=0`$, then $`D(\gamma)=0`$ since there is at least one infinite place. The strict inequality would then be impossible. The level hypothesis therefore gives $`j=\varrho+1`$ whenever $`T_1`$ has an element. At that level, the two row spans in $`i_j(p)`$ are identical for every $`p`$. Equivalently, the conjugate-transposed row selections have the same columns up to reindexing, so they generate the same module. Its relative index in itself is $`1`$. For $`\gamma\in T_1`$ the maximum in the gauge is $`D(\gamma)`$, and both indices in the denominator are $`1`$. Consequently $`\mathfrak d^{*}_j(c,c',\gamma)=D(\gamma)`$ there.

Apply [the bound for the cut Bessel amplitude sum by near double-coset representatives](grh_enorm_amplitude_sum_le_class_size_top.md) to the stable set $`T_1`$, whose term discriminants are all nonzero. It bounds the norm by the sum over $`P_1`$ of $`\max\{0,d_{\mathrm{unip}}(S)\mathrm{size}_{\varrho+1}(D(\gamma))\}`$ on the near chosen representatives, with zero summands elsewhere. Since $`s`$ agrees with $`\chi_S`$, those representatives are exactly $`R_1`$. The summand on each of them equals $`F(\gamma)`$ by the preceding computation. This yields

```math
\|A_{S,\mathrm{cut},T_1}(c,s,c')\|_{[0,\infty]}\le \sum_{\gamma\in R_1}F(\gamma).
```

This application also covers empty $`T_1`$, when the discriminant hypothesis is vacuous and the sum is empty.

For $`T_0`$, put $`b(\gamma)=A^{\mathrm{abs}}_{S,\mathrm{cut}}(c,c',\gamma)`$, the [absolute Bessel amplitude](../definitions/grh_amplitude_abs.md) on the cut side. By [the bound of the amplitude by its absolute integral](grh_enorm_amplitude_le.md) this majorizes the norm of the individual amplitude, and hence

```math
\|A_{S,\mathrm{cut},T_0}(c,s,c')\|_{[0,\infty]}\le \sum_{\gamma\in P_0} b(\gamma).
```

Indeed, apply the triangle inequality on finite subsums and pass to their limit by the summability just established, using the supremum of the finite nonnegative subsums on the right.

Every $`\gamma`$ with $`b(\gamma)>0`$ is near. To see this, suppose $`\gamma`$ fails to be near. For every $`y`$, either $`y`$ or $`y'=\gamma_\infty^{-1}y`$ lies outside $`G_\infty^{\mathrm{box}}`$. The integrand of the [Schur integral](../definitions/grh_schur_integral.md) $`I^{\mathrm{Sch}}_{c,c'}(\gamma)`$ contains the factors $`\beta^0_c(y)`$ and, through the [Schur weight](../definitions/grh_schur_weight.md) $`\mathsf w^{\mathrm{Sch}}_{c',\gamma}(y)`$, $`\beta^0_{c'}(y')`$, where $`\beta^0_c`$ is the [boxed class cutoff](../definitions/grh_box_cutoff.md). The boxed cutoff is zero outside $`G_\infty^{\mathrm{box}}`$, so the integrand is zero everywhere. Now [the Schur bound for the squared cut Bessel amplitude](grh_amplitude_abs_sq_le.md) bounds $`b(\gamma)^2`$ by this zero Schur integral times the reverse Schur integral. This product is zero in $`[0,\infty]`$, even if the reverse integral is infinite, so $`b(\gamma)=0`$.

Take $`\gamma\in P_0`$ with $`b(\gamma)>0`$. The chosen representative $`\delta`$ of $`\mathsf U^0_c(g)\,\gamma\,\mathsf U^0_{c'}(g)`$ has the form $`u\gamma u'`$ with $`u\in \mathsf U^0_c(g)`$ and $`u'\in \mathsf U^0_{c'}(g)`$. Since $`u^{-1},u'\in\mathsf U(E)`$, stability of $`T_0`$ applied with left parameter $`u^{-1}`$ puts $`\delta`$ in $`T_0`$. The defining principal-level conditions put $`u`$ in $`\mathcal T(c,1,c)`$ and $`u'`$ in $`\mathcal T(c',1,c')`$. Applying [the multiplication of terms over matching double coset classes](grh_terms_over_mul.md) twice shows that $`\delta\in \mathcal T(c,s,c')`$, since its reduction label is $`1s1=s`$. Choose a witness $`y`$ to the nearness of $`\gamma`$, so both $`y`$ and $`\gamma_\infty^{-1}y`$ are boxed. Since $`u`$ and $`(u')^{-1}`$ belong to $`\mathsf U^0(E)`$, [archimedean specialization preserves frame-fixing Bessel subgroup membership](grh_rat_to_inf_mem_bessel_u0.md) for both multipliers at every infinite place. The [rescaled archimedean image](../definitions/grh_rat_to_inf.md) is a homomorphism, so for $`y_\delta=u_\infty y`$ we have

```math
\delta_\infty^{-1}y_\delta=(u'_\infty)^{-1}\gamma_\infty^{-1}y.
```

The componentwise subgroup memberships allow us to apply [invariance of boxed points under left multiplication](grh_mul_mem_boxed_points_iff.md) to $`y`$ with $`u_\infty`$ and to $`\gamma_\infty^{-1}y`$ with $`(u'_\infty)^{-1}`$. Both $`y_\delta`$ and $`\delta_\infty^{-1}y_\delta`$ are therefore boxed, so $`y_\delta`$ witnesses nearness of $`\delta`$. As $`\delta`$ is the chosen representative of its double coset and $`s`$ agrees with $`\chi_S`$, $`\delta\in R_0`$.

Thus every nonzero summand on $`P_0`$ belongs to a double coset indexed by $`R_0`$. For any finite subset of $`P_0`$, discard its zero summands and group the others by their chosen representatives. Each resulting subtotal is bounded by the sum over the entire corresponding double coset, since all summands are nonnegative. Taking the supremum over finite subsets gives

```math
\sum_{\gamma\in P_0}b(\gamma)\le \sum_{\delta\in R_0}\ \sum_{\eta\in \mathsf U^0_c(g)\,\delta\,\mathsf U^0_{c'}(g)}b(\eta).
```

For each $`\delta\in R_0`$, membership in $`P_0`$ gives the required term condition and $`D(\delta)\le N^fm_j(\delta)`$. Membership in $`T`$ gives level $`j`$. These are the three hypotheses of [the bound for the sum of absolute cut Bessel amplitudes over a double coset](grh_tsum_amplitude_abs_class_le.md), which bounds the inner sum by $`F(\delta)`$. It follows that $`\|A_{S,\mathrm{cut},T_0}(c,s,c')\|_{[0,\infty]}\le\sum_{\delta\in R_0}F(\delta)`$.

The sets $`R_0`$ and $`R_1`$ are disjoint and have union $`R(c,s,c')`$. Additivity of extended nonnegative sums on a disjoint union combines the two estimates with the triangle inequality and gives the stated bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L368-L394)

```lean
/-- For the cut Bessel functions and stable T of level j, ‖A_T(c,s,c')‖ is at most the sum of
ν·`Filling.classSize` j (`Filling.classGauge`) over near terms of T over (c,s,c') that represent
their classes 𝖴⁰_c(g)γ𝖴⁰_c'(g), and is 0 unless s agrees. -/
lemma enorm_amplitudeSum_le_classSize (hT : S.IsStable T) {j} (h : ∀ γ ∈ T, S.HasLevel j γ) c s
  c' : ‖S.amplitudeSum T c s c'‖ₑ ≤ ∑' γ : {γ ∈ T ∩ S.termsOver c s c' | S.Agrees s ∧
  S.IsNearRep c c' γ}, .ofReal (S.unipCovolume * S.classSize j (S.classGauge j c c' γ)) := by
  by_cases! ¬S.Agrees s; simp [amplitudeSum_eq_zero_of_not_agrees, *]
  let K := {γ | S.N ^ numInfPlaces E * S.minorNorm j γ < S.termDiscNorm γ}
  have sK : S.IsStable (T \ K) := by simp_all [IsStable, K, minorNorm, termDiscNorm,
    frameDisc_frameGram_besselU_mul, leadingMinor_frameGram_besselU_mul]
  have ι k : S.xRowsIndex ⊤ k = 1 :=
    relIndex_eq_one.2 (colLattice_le (col_mem_colLattice <| Subtype.mk · (by simp)))
  have p γ : S.termDisc γ = 0 → γ ∉ K := by simp_all [K, termDiscNorm, minorNorm]; bound
  simp [amplitudeSum_split T K]
  grw [← tsum_extend_zero Subtype.val_injective, ← tsum_comp_le_tsum_of_injective
    Subtype.val_injective, Summable.tsum_union_disjoint, enorm_add_le, amplitudeSum,
    enorm_tsum_le_tsum_enorm, enorm_amplitude_le, enorm_amplitudeSum_le_classSize_top,
    tsum_setElem_eq_tsum_setElem_sdiff _ _ fun _ ↦ id, tsum_mono_subtype (t := ⋃ δ ∈ {δ ∈ T \
    K ∩ S.termsOver c s c' | S.IsNearRep c c' δ}, doubleCoset δ (S.classUnip₀ c) (S.classUnip₀ c')),
    tsum_biUnion_le_tsum]
  gcongr with x x <;> obtain ⟨γ, ⟨t, k⟩, w⟩ := x
  simp [*, t.1, tsum_amplitudeAbs_class_le k _ (not_lt.1 t.2), Function.extend_val_apply]
  cases show j = ⊤ by grind [HasLevel]
  split <;> simp [*, classGauge, k.out.le, Function.extend_val_apply]
  exact fun γ ⟨⟨t, w⟩, z⟩ ↦ (mk_out_eq_mul _ _ γ).elim fun u ⟨a, v, b, o⟩ ↦ mem_biUnion ⟨o ▸
    ⟨(sK u⁻¹ (inv_mem a.1.1) _ b.1.1 _).2 t, by simpa using termsOver.mul (.mul a.1.2 w) b.1.2⟩,
    o ▸ .mul_of_mem_besselU0 (((pow_ne_zero 2 z).pos.trans_le amplitudeAbs_sq_le).ne'.imp_symm
    (by simp +contextual [schurIntegral, schurWeight, boxCutoff, indicator, IsNear, -mul_ite])) a.2
    b.2, by simp⟩ ((mem_quotToDoubleCoset_iff ..).2 rfl)
  repeat first | grind | simp_all [IsStable]
```
