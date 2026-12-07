---
type: lemma
title: "Second-moment bound for terms outside the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_bessel_frame_cast_succ, grh_energy_le_of_link_energy_le, grh_is_stable_bessel_s, grh_tail_scale_pow_four, grh_frame_image_term_position, grh_class_coord_eq_from_blocks, grh_eq_one_of_reduce_at_eq_one, grh_reduction_apply_congr, grh_mem_bessel_s_iff_frame_image, grh_int_gl_map_reduce_above_g, grh_mem_kf]
uses_definitions: [grh_stably_unram, grh_energy, grh_amplitude_sum, grh_rat_middle, grh_reduced_image, grh_bessel_energy, grh_filling_is_stable, grh_link_energy, grh_codim_factor, grh_u_of, grh_filling_is_admissible, grh_unip_covolume, grh_filling_classes, grh_bessel_coord, grh_side_2, grh_tail_scale, grh_main_energy, grh_fi_level, grh_fixes_norm_at_least, grh_reduce_above_g, grh_id_or_inv_adjoint, grh_vector_fixer, grh_is_normal_form, grh_class_coord, grh_incl_matrix, grh_reduce_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.energy_compl_besselS_le"
  module: "New.Filling.Moments"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Moments.lean"
  lines: "189-218"
  statement_hash: "9f86798a5ec5"
  proof_hash: "31d54bb24ead"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) filling of this shape over $`E`$. Assume that $`E`$ contains a primitive root of unity of order $`5040`$. For each $`i\in\{0,1\}`$, the following bound holds.

Write $`G_S(E)`$ for the unitary group of matrices over $`E`$ with its CM involution, for the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$. Let $`B_E=\mathsf S(E)`$ be its Bessel subgroup, taken for the [standard Gram matrix of the middle summand](../definitions/grh_rat_middle.md) $`T_{S,E}`$. Let $`B_f`$ be the Bessel subgroup for the finite adelic form in the lattice basis, and let $`K^{\mathrm{lat}}`$ be the lattice stabilizer. For $`j\in\{0,1\}`$ let $`\mathcal P_j`$ be the set of chosen places over the level prime $`g_j`$. With $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ and $`k_w`$ the residue field at $`w`$, put

```math
\mathsf G_S=\prod_{j\in\{0,1\}}\prod_{w\in\mathcal P_j}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w),\qquad
\overline B=\mathrm{red}(B_f\cap K^{\mathrm{lat}}),\qquad
\Omega_i=\{s\in\mathsf G_S:\exists t\in\overline B,\ s_i=t_i\}.
```

Here $`\overline B`$ is the [reduced image](../definitions/grh_reduced_image.md) of $`B_f`$, and $`s_i`$ is the entire tuple of matrices at the places in $`\mathcal P_i`$. Put $`T=G_S(E)\setminus B_E`$, let $`b`$ be the scale of $`S`$, and let $`d_{\mathrm{unip}}(S)`$ be the [unipotent covolume](../definitions/grh_unip_covolume.md). Let $`\mathcal C_S`$ be the [set of classes](../definitions/grh_filling_classes.md) and let $`I_S`$ be the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md), choosing one Bessel coordinate at each infinite place. Write $`A_{S,\sigma,T}(c,s,c')`$ for the [amplitude sum](../definitions/grh_amplitude_sum.md) for the fixed [side](../definitions/grh_side_2.md) $`\sigma`$ used in the conclusion of the [full energy bound from cut link energy](grh_energy_le_of_link_energy_le.md). It sums the amplitudes of the elements of $`T\cap\mathcal T(c,s,c')`$ in the complex Euclidean space indexed by $`I_S\times I_S`$, with the sum defined to be zero for a nonsummable family. Then, with the [Bessel energy](../definitions/grh_bessel_energy.md) $`d_1=|\overline B|\,|\mathcal C_S|\,|I_S|`$,

```math
\sum_{c\in\mathcal C_S}\sum_{c'\in\mathcal C_S}\sum_{s\in\Omega_i}
\frac{\|A_{S,\sigma,T}(c,s,c')\|^2}{d_{\mathrm{unip}}(S)^2}
\le (b^{12})^{-1}d_1.
```

## Proof

Fix $`i`$. Let $`f`$ be the number of infinite places of $`E`$, $`k=|\kappa|`$, $`g=g_0g_1`$, and let $`\tau=\tau_S`$ be the [tail scale](../definitions/grh_tail_scale.md). Set $`X=g_i^{2f}\in\mathbb N`$. We apply the [full energy bound from cut link energy](./grh_energy_le_of_link_energy_le.md) to $`T`$ and $`\Omega_i`$ with $`C=d_1`$, real bound parameter $`w=0`$, and link set $`R=\varnothing`$. [Discharging the size bounds for a filling datum](grh_of_size_bounds.md) gives $`d_1\ge0`$, $`d_{\mathrm{main}}\ge0`$ for the [main energy](../definitions/grh_main_energy.md), $`b>0`$, and $`d_{\mathrm{unip}}(S)>0`$. The prime $`g_i`$ is positive, so $`X\ne0`$. The stability equivalence for $`B_E`$ from the [two-sided unipotent stability of the rational Bessel subgroup](grh_is_stable_bessel_s.md) remains an equivalence after taking complements, which shows that $`T`$ is [stable](../definitions/grh_filling_is_stable.md) under $`\mathsf U(E)`$ on both sides.

For a frame index $`a\in\{0,\ldots,\varrho\}`$, write $`j_a`$ for its basis index and $`v_a`$ for the corresponding standard basis vector. Let $`F`$ be the matrix with columns $`v_a`$ and write $`\mathrm{lev}(j)`$ for the [level](../definitions/grh_fi_level.md) of $`j\in I_{\mathrm{Bessel}}`$. The frame and level definitions give $`\mathrm{lev}(j_a)=a`$, including $`a=\varrho`$ for the vector $`z`$. By [Bessel subgroup membership via frame coordinates](grh_mem_bessel_s_iff_frame_image.md), membership in the Bessel subgroup is equivalent to agreement of the entries of the frame columns with those of $`F`$ in every row $`j`$ and column $`a`$ with $`a\le\mathrm{lev}(j)`$. In particular, the first frame column of every Bessel subgroup element is $`v_0`$.

Take $`s\in\Omega_i`$. Choose $`t\in\overline B`$ with $`s_i=t_i`$ and an element $`l\in B_f\cap K^{\mathrm{lat}}`$ reducing to $`t`$. In the condition that $`s`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`X`$, use all tagged places $`((i,w),\epsilon)`$ with $`w\in\mathcal P_i`$ and $`\epsilon\in\{\mathrm{false},\mathrm{true}\}`$. At each tag use the frame coefficient vector with coefficient $`1`$ at $`0`$ and $`0`$ elsewhere. Its image under the frame inclusion is the nonzero vector $`v_0`$ over $`k_w`$. The first frame column of $`l`$ is $`v_0`$. Applying the [reduction with optional conjugation](../definitions/grh_reduce_above_g.md) $`\mathrm{red}^{\epsilon}_w`$ entrywise, with either Boolean value, preserves all entries of that column since they are $`0`$ or $`1`$. By the [reduction of conjugated integral stabilizer elements](grh_int_gl_map_reduce_above_g.md), the resulting matrix is $`\alpha_{J_w}^{\,\epsilon}(t(i,w))`$, the [identity or twisted inverse transpose](../definitions/grh_id_or_inv_adjoint.md) with Boolean $`\epsilon`$, where $`J_w`$ is the split Gram matrix of the lattice middle form over $`k_w`$. Since $`t(i,w)=s(i,w)`$, this matrix fixes $`v_0`$ for $`s`$ as well. These are precisely the conditions $`s\in\mathrm{Fixer}_S(w,(\epsilon,d_w))`$ for the [frame-vector stabilizer](../definitions/grh_vector_fixer.md), where $`d_w=(1,0,\ldots,0)`$ is the chosen coefficient vector over $`k_w`$. Each tag contributes a factor $`g_i`$, and the filling datum requires $`|\mathcal P_i|=f`$. Thus the product is $`g_i^{2f}=X`$, proving the required fixed-vector condition for every $`s\in\Omega_i`$.

Next, suppose $`\gamma\in T`$ is a term over $`(c,s,c')`$ for some $`s\in\Omega_i`$ and is [in normal form from the frame index](../definitions/grh_is_normal_form.md) $`0`$. Write $`p\in K^{\mathrm{lat}}`$ for its term position, so $`\mathrm{red}(p)=s`$. The normal-form condition gives a single $`\zeta\in E`$ with $`\zeta\overline\zeta=1`$ and, for each frame index $`a`$, coefficient vectors $`x_a,y_a\in E^{\varrho+1}`$ supported on indices at most $`a`$ such that $`Fx_a=\gamma Fy_a`$, $`x_a(a)=\zeta`$, and $`y_a(a)=1`$. At $`a=0`$ this gives $`\gamma v_0=\zeta v_0`$. By [the frame image of a term position in finite adelic coordinates](grh_frame_image_term_position.md), the first frame column of $`p`$ is the image of this column in finite adeles followed by the [coordinate matrix](../definitions/grh_class_coord.md) $`B_c^{-1}`$. Because $`\varrho>0`$ by the size conditions of the filling datum, the index $`j_0`$ lies in the first hyperbolic block since [the Bessel frame restricted to the first](grh_bessel_frame_cast_succ.md) $`\varrho`$ positions is the left injection. The [block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md) shows that $`B_c^{-1}`$ fixes $`v_0`$. Hence $`p_{j_0j_0}`$ is the finite adelic image of $`\zeta`$.

The unitary scalar matrix $`[\zeta]`$ belongs to the rank-one rational unitary group of the identity form. Its finite adelic image is integral because its only entry is $`p_{j_0j_0}`$ and $`p\in K^{\mathrm{lat}}`$, giving membership in the rank-one integral subgroup $`K_0`$ since membership in $`K_0`$ is checked on entries. Choose $`t\in\overline B`$ with $`s_i=t_i`$ as above and lift it to $`l\in B_f\cap K^{\mathrm{lat}}`$. The entry $`l_{j_0j_0}`$ is $`1`$. At every $`w\in\mathcal P_i`$, the reductions of $`p`$ and $`l`$ agree because their $`i`$-components agree. Taking the $`(j_0,j_0)`$ entry, using that [equal matrix entries have equal reductions at each chosen place](grh_reduction_apply_congr.md) for the entry $`1`$ of the identity and the definition of rank-one reduction for $`[\zeta]`$, shows that $`[\zeta]`$ reduces to the identity at each such $`w`$. Since $`1\le k`$, the [triviality of rational unitary stabilizers at a chosen congruence level](grh_eq_one_of_reduce_at_eq_one.md) applies in rank one with adelic conjugating element $`1`$. It gives $`[\zeta]=[1]`$ over $`E`$, hence $`\zeta=1`$.

Fix a basis row $`j`$. Induct on the frame column $`a`$ to show $`(\gamma F)_{ja}=F_{ja}`$ whenever $`a\le\mathrm{lev}(j)`$. For such an $`a`$, the induction hypothesis gives $`(\gamma F)_{ju}=F_{ju}`$ for every $`u< a`$. Each of these entries is zero, because $`j=j_u`$ would give $`\mathrm{lev}(j)=u< a`$. In row $`j`$ of $`Fx_a=\gamma Fy_a`$, the terms with index $`u< a`$ therefore vanish on both sides. The terms with $`u>a`$ vanish by the support conditions. The coefficients of column $`a`$ are both $`1`$ since $`\zeta=1`$, so the two entries in column $`a`$ agree. This proves the induction, including the case $`a=0`$. The frame-column criterion now gives $`\gamma\in B_E`$, contradicting $`\gamma\in T`$. Thus the normal-form implication in the general energy bound holds because its antecedent is false.

For the remaining size inequality put $`m=kf`$. The identities $`X^k=g_i^{2m}`$ and $`\tau^4=b^m`$ from the [fourth power of the tail scale](grh_tail_scale_pow_four.md), together with $`g_i\ge b^{10}`$, give

```math
\frac{\tau^{12}}{X^k}=\frac{b^{3m}}{g_i^{2m}}\le b^{-17m}.
```

By the formula for the [codimension factor](../definitions/grh_codim_factor.md) $`(b/g)^{kf}\,2\tau^2`$ and the bound $`g\le b^{23}`$,

```math
\tau^{18}\Bigl(\frac bg\Bigr)^{kf}2\tau^2=2\tau^{20}(b/g)^m
=\frac{2b^{6m}}{g^m}\ge 2b^{-17m}\ge b^{-17m}.
```

Here $`g>0`$ since it is a product of primes. Multiplying the combined inequality by the nonnegative $`d_{\mathrm{main}}`$ and applying the admissibility condition $`\tau^{18}(b/g)^{kf}2\tau^2\,d_{\mathrm{main}}\le d_1`$ yields $`(\tau^{12}/X^k)d_{\mathrm{main}}\le d_1=C`$. This bound holds for every link outside $`R`$. The [link energy](../definitions/grh_link_energy.md) over $`R=\varnothing`$ is zero because the index set for its innermost sum is empty, so it is bounded by the required $`0\cdot d_{\mathrm{unip}}(S)^2=0`$. Finally $`w=0`$ is nonnegative and $`d_1\le C`$ is equality. The general energy bound gives $`\mathcal E_S(A_{S,\sigma,T},\Omega_i)\le(1+(b^4)^{-1})^2\cdot0+(b^{12})^{-1}d_1`$. Expanding the definition of the [energy](../definitions/grh_energy.md) $`\mathcal E_S`$ gives the stated finite sum.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Moments.lean#L189-L218)

```lean
/-- Second moment bound: under `Filling.IsAdmissible`, for i = 0, 1, the energy `Filling.energy` of
the terms outside the Bessel subgroup S(E⁺), over the s whose i-th component is that of an element
of the image S̄ of S, is at most b⁻¹²d₁, d₁ = |S̄|·D_c, D_c = `Filling.columnDim`. -/
lemma energy_compl_besselS_le [StablyUnram E] i :
    energy (S.amplitudeSum (S.ratMiddle E).besselSᶜ) {s | ∃ t ∈ S.reducedImage besselS, s i = t i} ≤
  (S.b ^ 12)⁻¹ * S.besselEnergy := S.of_size_bounds (by
  intros; obtain _ := S.ϱ_le_k, @besselFrame_castSucc 𝔰 ⟨0, pos_of_gt S.ϱ_le⟩
  grw [energy_le_of_linkEnergy_le (by bound) (by grind [IsStable, S.isStable_besselS]) ?_ (by simp)
    (fun s h ↦ ⟨image (.map (.mk i) id) ⊤, (prod_image (by intro; grind)).ge,
    forall_mem_image.2 fun p _ ↦ ⟨⟨Pi.single (0 : Fin (𝔰.ϱ + 1)) 1, by simp⟩,
    .symm ?_⟩⟩) le_rfl le_rfl ∅ (by
    simp [S.card_chosenPlaces]; grw [← ok.mainEnergy_le, codimFactor, g_le_b_pow, ← le_levelPrime]
    simp [div_pow, field, pow_mul _ 4 2, tailScale_pow_four]; ring_nf; bound)
    (by simp [linkEnergy])]; simp
  · rintro ⟨γ, n, c, c', _, ⟨_, ⟨t, ht, rfl⟩, hs⟩, ⟨k, rfl, hk⟩, ζ, hζ, h⟩
    choose X Y e h using (h · bot_le)
    have h3 : (1⁻¹ * stdEmbFin (U.of isUnit_one (scalar Unit ζ) (by simp [mul_comm, hζ])) *
        1).1 () () = k.1.1 (𝔰.besselFrame 0) (𝔰.besselFrame 0) := by
      obtain _ := congrFun (e 0) (𝔰.besselFrame 0),
        congrFun₂ (hk ▸ frameImage_termPosition) (𝔰.besselFrame 0) 0
      simp_all [classCoord_eq_fromBlocks, mul_apply, U.of, mulVec_eq_sum, Fin.sum_univ_succ]
    have := S.eq_one_of_reduceAt_eq_one (by simp; omega) _ (mem_Kf.2 fun _ _ ↦
      h3 ▸ k.2.isIntMatrix _ _) fun w ↦ by
      ext; convert hs ▸ reduction_apply_congr 1 i w
        (mem_besselS_iff_frameImage.1 ht (𝔰.besselFrame 0) 0 bot_le)
      use congr(reduceAt _ ⟨$h3, _⟩); simp
    cases (by simpa [U.of] using congr($this.1 () ()) : ζ = 1)
    cases n (mem_besselS_iff_frameImage.2 fun j ↦
      wellFounded_lt.fix fun b ↦ by clear * - e h; grind [congrFun
      (e b) j, mulVec_apply_eq_sum, Fintype.sum_eq_single b, Matrix.one_apply, submatrix_apply])
  obtain ⟨_, ⟨k, hk, rfl⟩, h⟩ := h; have := (mem_besselS_iff_frameImage.1 hk · 0)
  simp [h, ← intGL_map_reduceAboveG, Units.smul_def]; simp_all [funext_iff, mulVec_eq_sum,
    inclMatrix, -Sum.forall, ite_eq_iff', ← Submonoid.one_def, ← ZeroMemClass.zero_def])
```
