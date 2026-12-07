---
type: lemma
title: "A linear map representing the bordered restriction period"
status: draft
source:
  kind: note
depends_on: [grh_is_conj_kernel_pair_grid_kernel, grh_is_open_level_of, grh_exists_reduction_k0_eq, grh_mem_principal_level_iff, grh_grid_modulus_one_ideal, grh_diagonal_period_form_form_rep, grh_chosen_level_inf_trivial_on_le, grh_principal_level_le_chosen_level, grh_pi_g_bar_dvd_grid_level_gen, grh_places_modulus_eq_union, grh_twist_one_spec, grh_level_norm_mem_and_not_mem_of_mem_q, grh_integrable_moderate_mul_forms, grh_finite_level_space, grh_inner_form_rep, grh_mem_kf, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_grid_level_forms, grh_grid_space, grh_grid_kernel, grh_chosen_level, grh_m_fold_twist, grh_data_level_places, grh_diagonal_period_form, grh_grid_modulus, grh_period_pairing, grh_is_chosen, grh_grid_diag_equiv, grh_parameters_2, grh_data_2, grh_grid_level_gen, grh_pi_g_bar, grh_data_chosen, grh_place_at, grh_space_quot_measure, grh_compact_mean, grh_principal_level, lib_unitary_group_hermitian_adelic, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_restrict_bordered"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "47-70"
  statement_hash: "d1c0ddb72204"
  proof_hash: "571147a11023"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with CM field $`E`$ and number of lifts $`m`$. Put $`V=V_{\mathrm{false}}(0,0)=Y_0`$ and $`W=V_{\mathrm{true}}(0,0)=Y_0\oplus\langle1\rangle`$, the offset-zero [grid spaces](../definitions/grh_grid_space.md), with the adelic frames specified by these grid spaces. Write $`G_X=G_{\infty,X}\times G_{f,X}`$ for the adelic unitary group in the coordinates of the frame of $`X`$. Let $`\iota:G_V\to G_W`$ be the block-diagonal embedding $`x\mapsto x\oplus1`$, with indices identified by the [diagonal bijection](../definitions/grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_0`$.

Let $`\mathcal V`$ be the space of forms on $`V`$ of type $`e^+_{\mathrm{false}}(0,0)`$, and let $`\mathcal W`$ be the space of forms on $`W`$ of type $`e^-_{\mathrm{true}}(0,0)`$, where $`e^\pm_z(a,b)`$ are the [archimedean kernels](../definitions/grh_grid_kernel.md) at a grid node. Here a form of type $`e`$ is a bounded continuous complex-valued function on the adelic group, left invariant under the rational subgroup in the given frame and right invariant under some open subgroup of the finite adelic group, and fixed by archimedean right convolution with $`e`$ whenever $`e`$ is integrable. A superscript $`K`$ denotes the subspace fixed under right translation by the finite adelic subgroup $`K`$.

For $`X=V,W`$, let $`K_{0,X}`$ be the stabilizer of the standard integral finite adelic lattice in $`G_{f,X}`$. Put $`a=\overline{\pi_G}^{\,b_1}`$, the [grid level generator](../definitions/grh_grid_level_gen.md), a power of the [conjugate](../definitions/grh_pi_g_bar.md) $`\overline{\pi_G}`$, and let $`K_X(a)`$ be the subgroup of $`K_{0,X}`$ whose matrices are congruent to the identity modulo $`a\widehat{\mathcal O}_E`$. Let $`H=K_{\mathrm{chosen}}`$ on $`V`$, the subgroup of $`K_{0,V}`$ reducing to the identity at every [chosen place](../definitions/grh_data_chosen.md) $`w`$. For each $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, let $`H_\vartheta`$ be the subgroup of $`K_{0,V}`$ reducing to the identity at every [level place](../definitions/grh_place_at.md) $`w_i`$ of the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_{\vartheta^{\mathrm{tame}}}`$ of the underlying tame character, the family consisting of the chosen places and the places in $`Q(\vartheta)`$.

For every $`g\in G_{\infty,W}`$ there exists a complex-linear map $`R:\mathcal W^{K_W(a)}\to\mathcal V^H`$ such that, for every $`\phi\in\mathcal W^{K_W(a)}`$, every $`\vartheta\in\mathrm{Twist}^{(m)}`$, and every $`y\in\mathcal V^{H_\vartheta}`$,

```math
\langle y,R\phi\rangle_V
=\int_{G_V}\overline{y(x)}\,\phi\bigl(\iota(x)(g,1)\bigr)\,d\mu_V(x).
```

Here the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_V`$ computes the integrals on the rational quotient, and the Petersson product $`\langle\cdot,\cdot\rangle_V`$ is conjugate-linear in its first argument.

## Proof

Fix $`g`$. The pair of kernels at $`(0,0)`$ on $`V`$ consists of conjugate order-zero cusp kernels by [the conjugacy of the two kernels at a grid node](grh_is_conj_kernel_pair_grid_kernel.md), applied with both index bounds $`0\le m`$. Thus pointwise conjugation takes $`y\in\mathcal V`$ to a form $`\overline y`$ of the complementary kernel type. At $`j=0`$, the weight in the [diagonal period pairing](../definitions/grh_diagonal_period_form.md) is $`1`$ and the scalar on the added line is the zeroth power of the flip scalar, hence the identity. Consequently $`\langle\overline y,\phi\rangle^{\mathrm{diag}}_{0,g}`$ gives the integral in the statement for every twist. Denote this common value by $`B_g(y,\phi)`$. The specialization of [the integrability of moderate weights against forms](grh_integrable_moderate_mul_forms.md) to this period gives integrability, and the bilinearity of the [period pairing](../definitions/grh_period_pairing.md) before conjugating $`y`$ gives conjugate-linearity in $`y`$ and linearity in $`\phi`$.

Write $`\rho_V`$ and $`\rho_W`$ for finite adelic right translation on the respective form spaces, and $`\iota_f`$ for the finite component of $`\iota`$. Right translation commutes with pointwise conjugation. Therefore [the invariance of the diagonal period under block translations](grh_diagonal_period_form_form_rep.md) at $`j=0`$ gives, for every $`k\in G_{f,V}`$,

```math
B_g\bigl(\rho_V(k)y,\rho_W(\iota_f(k))\phi\bigr)=B_g(y,\phi).
```

The subgroup $`H`$ is [open](grh_is_open_level_of.md) because the chosen places form a finite family. As an open subgroup of $`K_{0,V}`$ it is closed in $`K_{0,V}`$, which is compact by [part 3 of the description of the integral unitary subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). The open-level invariance of every form, part of the definition of a form, makes $`\rho_V`$ smooth. Let $`M=e_H`$ be the [mean](../definitions/grh_compact_mean.md) over $`H`$ for $`\rho_V`$, the normalized average over $`H`$. By the invariance of compact means, $`My\in\mathcal V^H`$ for every $`y\in\mathcal V`$. The order-zero cusp kernel on $`\mathcal V`$ and openness of $`H`$ give finite dimensionality of $`\mathcal V^H`$ by [the finiteness of level spaces](grh_finite_level_space.md).

Choose an orthonormal basis $`(e_i)`$ of $`\mathcal V^H`$ for the Petersson product and set

```math
R\phi=\sum_i B_g(e_i,\phi)e_i.
```

This is complex-linear in $`\phi`$ and has image in $`\mathcal V^H`$. Expanding $`z\in\mathcal V^H`$ in the orthonormal basis and conjugating its coefficients gives $`\langle z,R\phi\rangle_V=B_g(z,\phi)`$. The [Petersson invariance of finite right translation](grh_inner_form_rep.md) on forms of type $`e^+_{\mathrm{false}}(0,0)`$ shows that $`\rho_V(u)`$ preserves the Petersson product. Since $`\rho_V(u)R\phi=R\phi`$ for $`u\in H`$, the value $`\langle\rho_V(u)y,R\phi\rangle_V`$ is constant on $`H`$, equal to $`\langle y,R\phi\rangle_V`$. Applying the compact mean of a functional constant on orbits to this conjugate-linear functional yields

```math
\langle y,R\phi\rangle_V=\langle My,R\phi\rangle_V=B_g(My,\phi).
```

Fix $`\vartheta\in\mathrm{Twist}^{(m)}`$, $`y\in\mathcal V^{H_\vartheta}`$, and $`\phi\in\mathcal W^{K_W(a)}`$. For each $`u\in H`$, we show that $`B_g(\rho_V(u)y,\phi)=B_g(y,\phi)`$. Let $`\mathfrak m_0=\mathfrak m_1`$, the [grid modulus](../definitions/grh_grid_modulus.md) of the trivial twist, and write $`\mathrm{red}_{\mathfrak m_0}`$ for reduction on $`K_{0,V}`$. The ideal of $`\mathfrak m_0`$ is nonzero and no prime divisor of it has its conjugate among its prime divisors, as required of a grid modulus. Since $`u\in K_{0,V}`$, [the existence of supported elements with prescribed reduction](grh_exists_reduction_k0_eq.md) gives $`v\in K_{0,V}`$ supported on the prime divisors of $`\mathfrak m_0`$ and their conjugates, with

```math
\mathrm{red}_{\mathfrak m_0}(v)=\mathrm{red}_{\mathfrak m_0}(u)^{-1}.
```

Then $`uv`$ reduces to the identity. By [the ideal of the trivial-twist grid modulus](grh_grid_modulus_one_ideal.md), the ideal of $`\mathfrak m_0`$ is $`(a)`$, so [the membership criterion for principal levels](grh_mem_principal_level_iff.md) gives $`uv\in K_V(a)`$. The number $`1`$ has upper logarithmic exponent $`0`$ by [the constant rule, part 3](grh_has_log_bound_rules.md), and $`b_1`$ has lower logarithmic exponent $`\log b-2`$ by [the scale bounds, part 19](grh_has_log_bound_scales.md), where $`\log b`$ is the stored weight scale of $`D`$. The [admissibility conditions](../definitions/grh_data_2.md) give $`22\le s\le 32\log x`$ for the tower exponent $`s=22(e+1)`$ with $`e\in\mathbb N`$, and $`\log b\ge 10^6\log x_1\ge 10^{12}\log x`$. Hence $`\log b\ge 10^{12}\cdot 22/32>2`$, so $`0<\log b-2`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$, hence $`b_1\ne0`$.

The [grid-level divisibility lemma](grh_pi_g_bar_dvd_grid_level_gen.md) gives $`\overline{\pi_G}\mid a`$, so [the inclusion of principal levels of multiples](grh_principal_level_le_chosen_level.md) of $`\overline{\pi_G}`$ in the chosen level gives $`K_V(a)\subseteq H`$. Thus $`v=u^{-1}(uv)`$ lies in $`H`$.

By [the description of the trivial twist](grh_twist_one_spec.md), its underlying tame character is trivial and $`Q(1)=\varnothing`$. Applying [the places of the modulus](grh_places_modulus_eq_union.md) to this character with exponent $`b_1\ne0`$ shows that the prime divisors of $`\mathfrak m_0`$ are exactly the [chosen](../definitions/grh_is_chosen.md) places. For each $`w\in Q(\vartheta)`$, [the level-norm membership criterion](grh_level_norm_mem_and_not_mem_of_mem_q.md) applied at $`w`$ and its conjugate shows that neither divides $`\overline{\pi_G}`$. Neither is therefore a prime divisor of $`\mathfrak m_0`$. The support condition on $`v`$ gives $`v_w=1`$ by the [description of supported elements](../definitions/grh_supported_on.md). We have proved that $`v`$ lies in the intersection of $`H`$ with the subgroup trivial at the places of $`Q(\vartheta)`$. By [the inclusion of this intersection in the twisted level](grh_chosen_level_inf_trivial_on_le.md) this intersection is contained in $`H_\vartheta`$, so $`\rho_V(v)y=y`$.

The finite embedding $`\iota_f`$ inserts an identity block and relabels the indices. For $`k\in K_V(a)`$ the entries of $`\iota_f(k)`$ are integral, so $`\iota_f(k)\in K_{0,W}`$ by [the entrywise criterion](grh_mem_kf.md). Its difference from the identity is a relabelling of the block diagonal matrix with blocks $`k-I`$ and $`0`$, whose entries lie in $`a\widehat{\mathcal O}_E`$. Thus $`\iota_f(k)\in K_W(a)`$. In particular $`\rho_W(\iota_f(uv))\phi=\phi`$. Applying diagonal equivariance with $`k=uv`$ and using $`\rho_V(uv)y=\rho_V(u)\rho_V(v)y=\rho_V(u)y`$ now gives

```math
B_g(\rho_V(u)y,\phi)=B_g(\rho_V(uv)y,\phi)=B_g(y,\phi).
```

Apply the compact mean of a functional constant on orbits to the conjugate-linear functional $`B_g(\cdot,\phi)`$ to obtain $`B_g(My,\phi)=B_g(y,\phi)`$. Together with the Petersson identity for $`R`$, this proves the asserted formula. The construction of $`R`$ uses only $`D`$ and $`g`$, so the same map works for all the indicated twists and test forms.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L47-L70)

```lean
/-- For g real, some linear r from `Data.gridLevelForms` 0 (forms on Y₀ ⊕ ⟨1⟩) to forms of level
K(g₀g₁) = `Data.chosenLevel` on Y₀ has ⟨y, rφ⟩ = ∫ ȳ(x) φ((x ⊕ 1)g) dx for all φ, ϑ and y of
principal level `Data.levelPlaces` ϑ. -/
lemma exists_restrict_bordered g : ∃ r : D.gridLevelForms 0 →ₗ[ℂ] levelSpace ((gridSpace ..).formRep
  (D.gridKernel false 0 0 false)) chosenLevel, ∀ φ (ϑ : D.MFoldTwist), ∀ y ∈ levelSpace (formRep ..)
  (levelOf (D.levelPlaces ϑ).placeAt ⊥), (gridSpace ..).petersson y (r φ) = diagonalPeriodForm ϑ
  zero_le g (conjForm (isConjKernelPair_gridKernel (by simp) false).2 y) φ := by
  have he := @isConjKernelPair_gridKernel _ D false 0 0 (by simp) false
  rcases (⟨(·.2.exists_level.elim fun K h ↦ .mono K.mem_nhds_one (Subtype.ext ∘ funext ∘ h ·))⟩ :
    IsSmoothRep ((gridSpace ..).formRep (D.gridKernel false 0 0 false))),
    (gridSpace ..).finite_levelSpace he.1 ⟨D.chosenLevel, isOpen_levelOf⟩
  refine let A :=
      (diagonalPeriodForm 1 zero_le g ∘ₛₗ conjForm he.2).flip.compr₂ₛₗ (starLinearEquiv ℂ).1
    let r := .applyₗ 1 ∘ₗ .adjoint.1 ∘ₛₗ A.domRestrict₁₂ ..
    ⟨r, fun φ ϑ y m ↦ star_injective ((map_compactMean_of_const (innerₛₗ _ (r φ).1) fun u c ↦
    ?_).symm.trans
      ((((A φ).domRestrict _).adjoint_inner_left ⟨_, compactMean_mem_levelSpace y⟩ _).trans ?_))⟩
  simpa [(r φ).2 ⟨u, c⟩] using! inner_formRep u (r φ) y
  simp [-diagonalPeriodForm]; apply map_compactMean_of_const; rintro _ ⟨u, c, rfl⟩
  have ⟨v, b, e⟩ := exists_reductionK₀_eq ((gridModulus 1).reductionK₀ u)⁻¹
  have w := (Modulus.mem_principalLevel_iff gridModulus_one_ideal (u * v)).2 (by simp [e])
  rw [← D.diagonalPeriodForm_formRep ϑ (u * v), φ.2 ⟨_, _⟩]
  simp [A, periodPairing, ← mem_levelSpace_formRep_iff.1 m v (D.chosenLevel_inf_trivialOn_le ϑ
    ⟨(D.chosenLevel.mul_mem_cancel_left ⟨u, c, rfl⟩).1 (principalLevel_le_chosenLevel
    piGBar_dvd_gridLevelGen w), by simp_all [places_modulus_eq_union, IsChosen,
    Gf.mem_supportedOn.1 b, twist_one_spec, levelNorm_mem_and_notMem_of_mem_Q _ ϑ.1.1]⟩) (_ * u.1)]
  simp_all [principalLevel, mem_Kf, reindex_equiv (D.gridDiagEquiv 0)]; exact ⟨0, by simp⟩
```
