---
type: lemma
title: "Level, frame products, and reduction in a frame-fixing unipotent double coset"
status: draft
source:
  kind: note
depends_on: [grh_is_stable_has_level, grh_frame_gram_inv_mul_mul, grh_mem_bessel_u0_iff, grh_terms_over_mul, grh_principal_level_eq_unitary_level, grh_frame_image_term_position, grh_coe_term_position, grh_frame_image_mul_of_mem_bessel_u0, grh_frame_image_mul, grh_apply_inr_of_mem_bessel_u, grh_to_lat_basis_mem_bessel_u, grh_incl_h_fin_mem_bessel_h, grh_mem_unitri_group_of_mem_floor_group, grh_bessel_s_le_normalizer_bessel_u]
uses_definitions: [grh_class_unip0, grh_filling_has_level, grh_frame_products, grh_terms_over, grh_frame_middle, grh_term_position, grh_g_idele, grh_lat_middle, grh_e_star, grh_frame_image, grh_class_coord, grh_filling_2, grh_filling_classes, grh_g_res, grh_rat_to_fin, grh_is_normal_form, grh_term_disc]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.terms_of_class_spec"
  module: "New.Filling.ThinClasses"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/ThinClasses.lean"
  lines: "25-39"
  statement_hash: "ef53bc8376ed"
  proof_hash: "34f81197696a"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak s`$ be a shape of rank $`\varrho`$ with finite index set $`\kappa`$, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. Write $`\mathbb A_{E,f}`$ for the finite adele ring, $`\widehat{\mathcal O}_E`$ for its subring of everywhere integral adeles, and $`g`$ for the [product of the two level primes viewed as a finite idele](../definitions/grh_g_idele.md), a unit of $`\mathbb A_{E,f}`$. Write $`f=(e_0,\ldots,e_{\varrho-1},z)`$ for the ordered frame, and let $`M=\kappa\sqcup\{z\}`$ be the index set of the middle block.

Let $`j\in\{0,\ldots,\varrho+1\}`$, let $`c,c'\in\mathcal C_S`$ be [classes](../definitions/grh_filling_classes.md), let $`s\in\mathsf G_S`$ be an element of the [residue group at the chosen places](../definitions/grh_g_res.md), and let $`\gamma\in G_S(E)`$. For a rational element $`\eta\in G_S(E)`$, let $`P_\eta=\mathrm{pos}_S(c,c',\eta)=h_c^{-1}\eta_fh_{c'}`$ be its [term position](../definitions/grh_term_position.md). Here $`\eta\mapsto\eta_f`$ is the [finite adelic image in the lattice basis](../definitions/grh_rat_to_fin.md). Assume that $`P_\gamma`$ belongs to the lattice stabilizer $`K^{\mathrm{lat}}`$ and has reduction $`\mathrm{red}(P_\gamma)=s`$, and that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. The level condition requires that $`\gamma`$ be in [normal form from index](../definitions/grh_is_normal_form.md) $`j`$, that the leading principal minor of size $`j`$ of the [frame product matrix](../definitions/grh_frame_products.md) $`Z(\gamma)`$ be nonzero, and that the [term discriminant](../definitions/grh_term_disc.md) satisfy $`\mathfrak d_S(\gamma)\ne0`$ if and only if $`\varrho< j`$.

For a class $`d`$, let $`\mathsf U^0_d(g)`$ be the [frame-fixing class unipotent subgroup](../definitions/grh_class_unip0.md): the rational Bessel unipotents $`u`$ that fix every vector of $`f`$ and whose position $`h_d^{-1}u_fh_d`$ lies in the principal congruence subgroup $`K(g)=\ker(\mathrm{red}\colon K^{\mathrm{lat}}\to\mathsf G_S)`$. For every $`\delta\in G_S(E)`$ with $`\delta\in\mathsf U^0_c(g)\,\gamma\,\mathsf U^0_{c'}(g)`$, the element $`\delta`$ has level $`j`$, its frame product matrix satisfies $`Z(\delta)=Z(\gamma)`$, and $`P_\delta`$ belongs to $`K^{\mathrm{lat}}`$ with reduction $`s`$. Moreover, put $`W_\gamma=(J_{\mathrm{lat}}P_\gamma)_{f,f}`$, where $`J_{\mathrm{lat}}`$ is the split Gram matrix built from the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$. Let $`X_\gamma=(W_\gamma)_X`$ be the submatrix of the first $`\varrho`$ rows of $`W_\gamma`$, retaining all frame columns, and let $`Y_\eta=(P_\eta)_{M,f}`$. Then for every $`i\in M`$,

```math
\mathrm{col}_i\bigl((Y_\delta-Y_\gamma)^*\bigr)
\in g\,\mathrm{span}_{\widehat{\mathcal O}_E}
\bigl\{\mathrm{col}_a(X_\gamma^*)\mid 0\le a<\varrho\bigr\}.
```

Here $`*`$ on matrices denotes conjugate transpose for the finite adelic involution. The frame product matrix $`Z(\eta)`$ is formed with the rational split Gram matrix and has entries $`h(f_a,\eta f_b)`$.

## Proof

Write $`\delta=u\gamma x`$ with $`u\in\mathsf U^0_c(g)`$ and $`x\in\mathsf U^0_{c'}(g)`$. Both elements lie in the rational Bessel unipotent subgroup, as does $`u^{-1}`$. The [stability of the level sets under left and right Bessel unipotent multiplication](grh_is_stable_has_level.md), applied with left input $`u^{-1}`$ and right input $`x`$, shows that $`\delta`$ has level $`j`$ because $`\gamma`$ has level $`j`$.

Let $`F(y)`$ be the square submatrix of $`y`$ on the frame rows and columns. By the [transformation of the frame Gram matrix under left and right Bessel unipotent multiplication](grh_frame_gram_inv_mul_mul.md),

```math
Z(\delta)=F(u^{-1})^*Z(\gamma)F(x).
```

The elements $`u^{-1}`$ and $`x`$ fix each frame vector, so [Bessel frame stabilizer membership via the frame submatrix](grh_mem_bessel_u0_iff.md) gives $`F(u^{-1})=F(x)=I`$. This proves $`Z(\delta)=Z(\gamma)`$.

Put $`L=h_c^{-1}u_fh_c`$ and $`R=h_{c'}^{-1}x_fh_{c'}`$. Multiplicativity of $`\eta\mapsto\eta_f`$ gives $`P_\delta=LP_\gamma R`$ by cancellation of the adjacent class representatives. The two outer factors lie in $`K(g)`$ by the definitions of $`\mathsf U^0_c(g)`$ and $`\mathsf U^0_{c'}(g)`$. Therefore the product lies in $`K^{\mathrm{lat}}`$ and its reduction is $`1\cdot s\cdot1=s`$.

For any matrix $`Q`$ on the split basis, write $`Q[\ast,f]`$ for its [frame image](../definitions/grh_frame_image.md), the matrix of its frame columns. [The frame image of a term position in finite adelic coordinates](grh_frame_image_term_position.md) expresses $`P_\eta[\ast,f]`$ as the entrywise finite adelic image of the rational frame columns of $`\eta`$, multiplied on the left by the [coordinate matrix](../definitions/grh_class_coord.md) $`B_c^{-1}`$ of the class $`c`$. Since $`x`$ fixes the rational frame, the frame columns of $`u\gamma x`$ equal those of $`u\gamma`$, because [right multiplication by the Bessel frame-fixing subgroup preserves the frame image](grh_frame_image_mul_of_mem_bessel_u0.md). Thus $`P_\delta[\ast,f]=P_{u\gamma}[\ast,f]`$. The position of $`u\gamma`$ is $`LP_\gamma`$, so the [frame image of a product](grh_frame_image_mul.md) gives

```math
P_\delta[\ast,f]=L\,P_\gamma[\ast,f].
```

With $`c`$ at both ends, the [term-position formula](grh_coe_term_position.md) gives $`L=B_c^{-1}\iota(u)B_c=h_c^{-1}u_fh_c`$, where $`\iota`$ applies the finite adelic embedding entrywise. Since $`u`$ is rational Bessel unipotent, $`\iota(u)`$ still has zero blocks below the level diagonal and identity blocks on it. The [change to the lattice basis](grh_to_lat_basis_mem_bessel_u.md) therefore puts $`u_f`$ in the adelic Bessel unipotent subgroup. The chosen representative of $`c`$ maps to $`h_c`$ under the [finite adelic inclusion into the Bessel subgroup](grh_incl_h_fin_mem_bessel_h.md), so $`h_c`$ and its inverse belong to the floor group at $`\varrho+1`$. By the [floor-group inclusion](grh_mem_unitri_group_of_mem_floor_group.md), $`h_c^{-1}`$ belongs to $`Q_{\varrho+1}`$, which [normalizes the Bessel unipotent subgroup](grh_bessel_s_le_normalizer_bessel_u.md). Hence $`L=h_c^{-1}u_fh_c`$ belongs to that subgroup in lattice coordinates. For each middle index $`i`$, the [identity entries outside the first row block and the last column block](grh_apply_inr_of_mem_bessel_u.md) show that row $`i`$ of $`L-I`$ vanishes outside the last block, indexed by the $`e_a^*`$ for $`0\le a<\varrho`$. Here $`e_a^*`$ denotes the basis vector paired with $`e_a`$ in the hyperbolic block. The row of $`J_{\mathrm{lat}}`$ at $`e_a`$ has its sole nonzero entry, a $`1`$, at $`e_a^*`$. Consequently, the row of $`P_\gamma[\ast,f]`$ at $`e_a^*`$ is exactly row $`a`$ of $`X_\gamma`$. Taking the middle row $`i`$ in the frame-image identity therefore gives, for every frame column $`b`$,

```math
(Y_\delta-Y_\gamma)_{ib}=\sum_{a=0}^{\varrho-1} L_{i,e_a^*}(X_\gamma)_{ab}.
```

Since $`L\in K(g)`$, the [equality of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md) and the definition of the principal congruence subgroup $`\Gamma_J(g)`$ show that every entry of $`g^{-1}(L-I)`$ belongs to $`\widehat{\mathcal O}_E`$. The indices $`i`$ and $`e_a^*`$ are in different blocks, so $`t_a=g^{-1}L_{i,e_a^*}`$ is integral. Since complex conjugation preserves everywhere-integral finite adeles, its conjugate $`\overline{t_a}`$ is integral as well. The involution fixes $`g`$ because it is the image of a rational integer. Conjugating the row identity and writing it as a column gives

```math
\mathrm{col}_i\bigl((Y_\delta-Y_\gamma)^*\bigr)
=g\sum_{a=0}^{\varrho-1}\overline{t_a}\,\mathrm{col}_a(X_\gamma^*).
```

This is the required scaled column-lattice membership for each $`i`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/ThinClasses.lean#L25-L39)

```lean
/-- Let γ have level j and h_c⁻¹γh_c' ∈ K. Every δ in the class of γ has level j, the same Z and
the same reduction, and the middle parts of the frame images of h_c⁻¹δh_c' and h_c⁻¹γh_c'
differ by rows in g·(Ô-span of the first ϱ rows of Z(h_c⁻¹γh_c')); Z(γ) = (h(f_j, γf_l)), f the
frame. -/
lemma Filling.terms_of_class_spec δ (m : δ ∈ doubleCoset γ (S.classUnip₀ c) (S.classUnip₀ c')) :
    S.HasLevel j δ ∧ S.frameProducts δ = S.frameProducts γ ∧ δ ∈ S.termsOver c s c' ∧ ∀ i,
  (frameMiddle (S.termPosition c c' δ) - frameMiddle (S.termPosition c c' γ))ᴴ.col
  i ∈ S.gIdele • colLattice (Ô E) (xRows ((S.latMiddle _).frameGram (S.termPosition c c' γ)))ᴴ := by
  obtain ⟨u, ⟨U, hu⟩, x, ⟨X, hx⟩, rfl⟩ := mem_doubleCoset.1 m
  refine ⟨(isStable_hasLevel j _ (inv_mem hu.1) _ hx.1 _).2 h, (frameGram_inv_mul_mul (inv_mem hu.1)
    hx.1).trans (by simp_all [mem_besselU0_iff.1]), by simpa using termsOver.mul (.mul U.2 hk) X.2,
    fun i ↦ ⟨_, ⟨_, (star_mem_Ô <| (S.principalLevel_eq_unitaryLevel.le (x :=
    termPosition ..) U.2).2 (.inr (.inl i)) <| eStar ·), rfl⟩, ?_⟩⟩
  rw [frameMiddle, show frameImage _ = frameImage (S.termPosition c c u * S.termPosition c c' γ) by
    simp [↓frameImage_termPosition, coe_termPosition,
      classCoord, ↓frameImage_mul_of_mem_besselU0 hx, ↓frameImage_mul]]
  simp [funext_iff, mul_apply, mulVec_eq_sum, frameGram, splitGram, apply_inr_of_mem_besselU
    (hu.1.termPosition_mem_besselU c), show star S.gIdele = S.gIdele by ext; simp [gIdele],
    ← Units.smul_def, mul_comm]
```
