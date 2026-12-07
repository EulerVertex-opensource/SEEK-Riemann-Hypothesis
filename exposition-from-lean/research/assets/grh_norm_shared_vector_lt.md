---
type: lemma
title: "Archimedean bound for shared frame coordinates at level $j$"
status: draft
source:
  kind: note
depends_on: [grh_exists_norm_le_of_bessel_size_le, grh_basis_scale_bessel_frame, grh_frame_matrix_unitriangular, grh_basis_scale_ne_zero, grh_frame_image_mul_vec, grh_frame_image_mul_of_mem_bessel_u0, grh_frame_image_one_mul_vec, grh_norm_frame_products_le, grh_rat_to_inf_apply, grh_exists_frame_image_eq_of_is_normal_form, grh_frame_products_mul_vec_of_frame_image_eq, grh_det_padded_leading]
uses_definitions: [grh_filling_is_near, grh_filling_has_level, grh_padded_leading, grh_frame_products, grh_frame_image, grh_shape_n, grh_boxed_points, grh_basis_scale, grh_bessel_frame, grh_frame_vector, grh_box_size, grh_filling_is_admissible, grh_bessel_index, grh_rat_to_inf, grh_is_normal_form, grh_term_disc, grh_bessel_u, grh_filling_kappa, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.HasLevel.norm_shared_vector_lt"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "93-125"
  statement_hash: "ce5207847cf7"
  proof_hash: "fed3e574b38f"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape of rank $`\varrho`$, and let $`S`$ be [admissible](../definitions/grh_filling_is_admissible.md) filling data for $`E`$ and $`\mathfrak s`$, with scale $`b`$ and prime $`N`$. Put $`n=\varrho+1`$ and $`I=\{0,\ldots,n-1\}`$. The group $`G_S(E)`$ is the unitary group of the form with $`\varrho`$ hyperbolic pairs, the identity form on $`X_0`$, and Gram entry $`-N`$ on $`z`$. Write $`F:E^I\to E^{I_{\mathrm{Bessel}}}`$ for the coordinate inclusion of the ordered frame $`(e_0,\ldots,e_{\varrho-1},z)`$ into the coordinates indexed by the [Bessel basis index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, and write $`Z(\gamma)`$ for the [matrix of frame products](../definitions/grh_frame_products.md), with entries $`h(f_r,\gamma f_c)`$ in this frame.

Let $`\gamma\in G_S(E)`$ and $`j\in\{0,\ldots,n\}`$. Suppose $`\gamma`$ is [near](../definitions/grh_filling_is_near.md), meaning that some $`y`$ in the set $`G_\infty^{\mathrm{box}}`$ of [boxed points](../definitions/grh_boxed_points.md) also satisfies $`\gamma_\infty^{-1}y\in G_\infty^{\mathrm{box}}`$, where $`\gamma_\infty`$ is the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$. Suppose also that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$, meaning that it is in [normal form](../definitions/grh_is_normal_form.md) from index $`j`$, the leading $`j\times j`$ minor of $`Z(\gamma)`$ is nonzero, and $`\varrho< j`$ if and only if the [term discriminant](../definitions/grh_term_disc.md) $`\mathfrak d_S(\gamma)`$ is nonzero.

Let $`u\in G_S(E)`$, $`\ell\in I`$, and $`Y\in E^{I\times I}`$. Assume that $`u`$ belongs to the subgroup $`\mathsf U^0`$ of block upper unitriangular elements that fix each frame vector, that $`j\le \ell`$, and that $`Y=\mathrm{pad}_j(Z(\gamma))`$ is the [padded leading matrix](../definitions/grh_padded_leading.md). Here the block levels on $`e_i`$, the middle summand, and $`e_i^*`$ are respectively $`i`$, $`\varrho`$, and $`2\varrho-i`$. The rows of $`Y`$ indexed by $`r< j`$ are the corresponding rows of $`Z(\gamma)`$, and its remaining rows are those of the identity. The level hypothesis ensures that $`Y`$ is invertible. Then for every infinite place $`v`$ of $`E`$ and every $`a\in\{0,\ldots,\varrho-1\}`$,

```math
2\left|\Phi_v\left(\left[(u\gamma)F\bigl((\det Y)\mathrm{col}_\ell(Y^{-1})\bigr)\right]_{e_a}\right)\right|< g_0^{n^4},
```

where the level prime $`g_0`$ of $`S`$ is viewed as a real number. At $`j=0`$ the padded matrix is the identity. At $`j=n`$ there is no $`\ell\in I`$ satisfying $`j\le \ell`$.

## Proof

Fix $`v`$ and $`a`$. Write $`\delta_\ell`$ for the $`\ell`$-th coordinate vector in $`E^I`$. The level hypothesis puts $`\gamma`$ in normal form from $`j`$, so [matching frame images with prescribed tail coefficients](grh_exists_frame_image_eq_of_is_normal_form.md), applied to $`\delta_\ell`$, gives $`w,x_0\in E^I`$ with $`Fw=\gamma Fx_0`$ and $`(x_0)_r=(\delta_\ell)_r`$ for every $`r\ge j`$. For this matching pair, the [frame-product identity for equal frame images](grh_frame_products_mul_vec_of_frame_image_eq.md) gives $`Z(\gamma)x_0=-Nw_{\varrho}\delta_{\varrho}`$. Thus for $`r< j\le\ell\le\varrho`$, the $`r`$-th entry of $`Yx_0`$ is $`(Z(\gamma)x_0)_r=0=(\delta_\ell)_r`$. For $`r\ge j`$, the identity rows of $`Y`$ give $`(Yx_0)_r=(x_0)_r=(\delta_\ell)_r`$. Hence $`Yx_0=\delta_\ell`$. Since $`Y=\mathrm{pad}_j(Z(\gamma))`$, the [determinant formula for the padded leading matrix](grh_det_padded_leading.md) identifies $`\det Y`$ with the leading minor, which is nonzero by the level hypothesis. Therefore $`x_0=Y^{-1}\delta_\ell=\mathrm{col}_\ell(Y^{-1})`$. Denoting this column by $`x`$, we have $`Fw=\gamma Fx`$. Since $`u`$ fixes the frame pointwise, $`(u\gamma)Fx=uFw=Fw`$. Thus the complex scalar inside the absolute value in the claimed inequality is $`\det(\Phi_v(Y))\Phi_v(w_a)`$, where $`\Phi_v`$ is applied entrywise to matrices and vectors and commutes with the determinant.

Choose $`p\in G_\infty^{\mathrm{box}}`$ witnessing nearness, and set $`q=\gamma_\infty^{-1}p\in G_\infty^{\mathrm{box}}`$. Write $`\gamma_v=(\gamma_\infty)_v`$, so that $`q_v=\gamma_v^{-1}p_v`$. Let $`P`$ denote the matrix of the frame inclusion over $`\mathbb C`$. Let $`D`$ be the diagonal matrix of the [basis scales](../definitions/grh_basis_scale.md) $`\lambda_v(i)`$ on the full basis, and let $`D_F`$ be the diagonal matrix of their restrictions $`d_k=\lambda_v(f_{\mathfrak s}(k))`$ to the frame, where $`f_{\mathfrak s}`$ is the [Bessel frame](../definitions/grh_bessel_frame.md). The scales are nonzero by [the nonvanishing of the normalized basis scales](grh_basis_scale_ne_zero.md), and $`DP=PD_F`$. The [entry formula for the rational-to-archimedean map](grh_rat_to_inf_apply.md) gives $`\gamma_v=D^{-1}\Phi_v(\gamma)D`$. Applying $`\Phi_v`$ to $`Fw=\gamma Fx`$ and multiplying by $`D^{-1}`$ therefore gives

```math
P D_F^{-1}\Phi_v(w)=\gamma_v P D_F^{-1}\Phi_v(x).
```

By the cut condition for the boxed point $`p`$, the Bessel size of $`p_v`$ is at most $`b^{6n+2}`$. [The operator-norm bound from Bessel size](grh_exists_norm_le_of_bessel_size_le.md) supplies $`L\in\mathsf U`$ in the complex group with $`\|Lp_v\|_{2\to2}\le b^{6n+2}`$, where $`\mathsf U`$ is the [block unitriangular subgroup](../definitions/grh_bessel_u.md). Set $`A=Lp_v`$. For each $`t\in G_\infty^{\mathrm{box}}`$ define the $`I\times I`$ complex matrix

```math
G_t=D_F P^{\mathsf T} A t_v^{-1}P D_F^{-1}.
```

Here $`P^{\mathsf T}`$ selects the frame coordinates. Since $`Ap_v^{-1}=L`$, [the upper unitriangularity of the Bessel frame submatrix](grh_frame_matrix_unitriangular.md) shows that $`P^{\mathsf T}Ap_v^{-1}P`$ is upper unitriangular in frame order. Conjugation by $`D_F`$ preserves its diagonal and its zeros below the diagonal, so $`\det G_p=1`$. Multiplying the rescaled shared-vector identity by $`D_F P^{\mathsf T} A p_v^{-1}`$ and using $`p_v^{-1}\gamma_v=q_v^{-1}`$ gives

```math
G_p\Phi_v(w)=G_q\Phi_v(x).
```

We next bound the entries of $`G_t`$ uniformly for boxed $`t`$. Its $`(k,c)`$ entry is $`d_k/d_c`$ times the frame coordinate $`k`$ of $`A t_v^{-1}f_c`$. The magnitude of this coordinate is at most $`\|A\|_{2\to2}\|t_v^{-1}f_c\|_2`$. The frame-box condition gives $`\|t_v^{-1}f_c\|_2\le b^{2n^2}`$. By [the formula for the basis scales along the Bessel frame](grh_basis_scale_bessel_frame.md), the common factor $`1/\sqrt{N}`$ cancels in $`d_k/d_c`$. Both exponents $`\varrho-k`$ and $`\varrho-c`$ are between $`0`$ and $`\varrho`$. Since $`1\le |\kappa_v|\le b^{23}`$, where $`\kappa_v`$ is the [scalar at infinity](../definitions/grh_filling_kappa.md), we obtain $`|d_k/d_c|\le b^{23\varrho}`$. With $`M=b^{5n^2}`$, this gives

```math
|(G_t)_{kc}|\le b^{23\varrho+6n+2+2n^2}\le M.
```

Indeed, the exponent is $`2n^2+29n-21\le5n^2`$ because $`n=\varrho+1\ge100001`$ by the bounds in the [filling data](../definitions/grh_filling_2.md).

Form the $`2n\times2n`$ block matrix

```math
C=\begin{pmatrix}G_p&-G_q\\0&\Phi_v(Y)\end{pmatrix}.
```

Let $`C'`$ be obtained by replacing column $`a`$ of the first block of columns by $`C\binom{\Phi_v(w)}{\Phi_v(x)}`$. This replacement column has upper block zero by the shared-vector identity for $`G_p`$ and $`G_q`$. Its lower block is the standard coordinate vector at $`\ell`$, since $`Yx`$ is that coordinate vector over $`E`$. By determinant multilinearity in the replaced column, every term from a column of $`C`$ other than the original column at that position vanishes because it repeats a column. Hence

```math
\det C'=\Phi_v(w_a)\det C=\Phi_v(w_a)\det(\Phi_v(Y)),
```

where the second equality uses block triangularity and $`\det G_p=1`$.

The entries of $`\Phi_v(Y)`$ have magnitude at most $`M`$. In its first $`j`$ rows this follows from [the archimedean bound for frame products of near elements](grh_norm_frame_products_le.md), and in its remaining rows it follows from $`M\ge1`$. The other blocks of $`C`$ satisfy the same bound, as do the entries of the replacement column. Applying the entrywise bound for the Euclidean operator norm and the determinant bound by the operator norm to $`C'`$ therefore yields

```math
|\det C'|\le\|C'\|_{2\to2}^{2n}\le\bigl((2n)^2M\bigr)^{2n}.
```

The filling data give $`n\le b`$ and $`b\ge1000`$. Thus $`(2n)^2\le b^4`$ and $`2\le b`$, so $`2|\det C'|\le b^{1+8n+10n^3}`$. For $`n\ge2`$ we have $`1+8n+10n^3\le13n^3<10n^4`$. Since $`b>1`$ and the filling data give $`b^{10}\le g_0`$, it follows that

```math
2|\det C'|< b^{10n^4}\le g_0^{n^4}.
```

The determinant identity identifies this with the required bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L93-L125)

```lean
/-- Shared vectors of a near γ of level j are short: for b ≥ j, D_j times the e_a-coordinate of
γf applied to column b of the inverse of `Filling.paddedLeading` j Z(γ) has absolute value below
q₀^((ϱ+1)⁴)/2 at every infinite place, q₀ = `Filling.levelPrime` 0. -/
lemma HasLevel.norm_shared_vector_lt (h : S.IsNear γ ∧ S.HasLevel j γ) {u b Y} (U :
  u ∈ besselU0) (hb : ↑j ≤ b.1) (H : paddedLeading j (S.frameProducts γ) = Y) v a : 2 * ‖Φ v
  ((frameImage (u * γ).1.1 *ᵥ Y.det • Y⁻¹ᵀ b) (.inl a))‖ < S.levelPrime 0 ^ 𝔰.n ^ 4 := by
  obtain ⟨⟨w, e⟩, t : 2 ≤ S.b, y, p, q⟩ :=
    H ▸ h.2.exists_shared_frame_vector hb, by grind [thousand_le_b], h.1
  have ⟨A, hu, r⟩ :=
    (mul_right_surjective (y v)⁻¹).exists.1 (exists_norm_le_of_besselSize_le (p v).2)
  let g {z} (_ : z ∈ S.boxedPoints) := of fun k c ↦ S.basisScale v (𝔰.besselFrame k) / S.basisScale
    v (𝔰.besselFrame c) * A.1.1 (𝔰.besselFrame k) ⬝ᵥ frameVector (z v) c
  let M := S.b ^ (5 * 𝔰.n ^ 2)
  have G z h k c : ‖@g z h k c‖ ≤ M := by
    simp [g, M, basisScale_besselFrame, field] at *
    grw [show ‖_ ⬝ᵥ _‖ ≤ _ from (PiLp.norm_apply_le ..).trans (A.1.1.l2_opNorm_mulVec _),
      r, (h v).1 c, boxSize, ← one_le_abs_kappa, abs_kappa_le]; simp
    gcongr <;> nlinarith [S.ϱ_le, 𝔰.ϱ.sub_le k]
  have k := by
    simpa [det_eq_one_of_unitriangular (Z :=
      g p) fun _ _ h ↦ congr(_ * $(frameMatrix_unitriangular hu _ _ h)).trans (by
      aesop)] using ((g p).fromBlocks (-g q) 0 (Y.map (Φ v))).det_updateCol_sum (.inl a.castSucc)
  have E k : ∑ c, Φ v (w c) * g p k c = ∑ c, Φ v (Y⁻¹ c b) * g q k c := by
    convert congr(S.basisScale v (𝔰.besselFrame k) * A.1 (𝔰.besselFrame k) ⬝ᵥ (y v)⁻¹ *ᵥ (Φ v ∘ $e /
      S.basisScale v)) <;> simp [g, entrywise, Finset.sum_div, Subgroup.coe_mul, frameVector,
      ite_div, apply_ite, -sum_sum_type, @Finset.sum_comm (Fin _)] <;> grind [basisScale_ne_zero]
  erw [mulVec_smul, map_mul, ← mulVec_mulVec, ← e, ← frameImage_mulVec, ← one_mul u,
    frameImage_mul_of_mem_besselU0 U, frameImage_one_mulVec,
    RingHom.map_det, mul_comm (det _), ← k (_ ∘ (w ⊕ᵥ Y⁻¹ᵀ b))]
  grw [← le_levelPrime, norm_det_le_norm_pow, l2_opNorm_le_of_apply (M := M) (by
    simp [updateCol_apply, E, by simpa [H] using congr(Φ v ∘ $(h.2.paddedLeading_mul_inv)ᵀ b)]
    simp [← H, paddedLeading]
    grind [norm_one, norm_zero, one_le_pow₀, one_le_b, IsNear.norm_frameProducts_le]), ← sq,
    card_sum, card_fin, Nat.cast_add, S.succ_le_b, ← two_mul, t, t]
  simp [M]
  gcongr <;> clear * - t <;> grind [S.ϱ_le]
```
