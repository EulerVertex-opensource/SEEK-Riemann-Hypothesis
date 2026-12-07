---
type: lemma
title: "Existence of a level under character agreement and vanishing terminal discriminant"
status: draft
source:
  kind: note
depends_on: [grh_norm_sq_middle_part_eq, grh_det_padded_leading, grh_exists_frame_image_eq_of_is_normal_form, grh_frame_products_mul_vec_of_frame_image_eq, grh_gap_has_common_flag_vector_of_le]
uses_definitions: [grh_chars_agree, grh_term_disc, grh_filling_has_level, grh_is_normal_form, grh_frame_image, grh_frame_products, grh_frame_disc, grh_padded_leading, grh_filling_2, grh_bessel_u, grh_unipotent_char, grh_rat_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.CharsAgree.exists_hasLevel"
  module: "New.Filling.CrudeEnergy"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeEnergy.lean"
  lines: "67-82"
  statement_hash: "a6dc3dee68ce"
  proof_hash: "2972ef3f0752"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and write $`a\mapsto\bar a`$ for its CM involution. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a [filling datum](../definitions/grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak s`$ and $`\gamma\in G_S(E)`$. Here $`G_S(E)`$ is the unitary group of the Hermitian form $`h`$ with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`U=\mathsf U(E)`$ be its rational [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), and for $`u\in U`$ write $`\chi_S(u)`$ for the value of the [finite Bessel character](../definitions/grh_unipotent_char.md) at the [finite adelic image](../definitions/grh_rat_to_fin.md) $`u_f`$.

Index the frame $`f=(e_1,\ldots,e_\varrho,z)`$ by $`I=\{0,\ldots,\varrho\}`$. Put $`Z(\gamma)=(h(f_a,\gamma f_b))_{a,b\in I}`$, the [frame product matrix](../definitions/grh_frame_products.md), let $`D_l`$ be the determinant of its upper-left $`l\times l`$ block with $`D_0=1`$, and let the [term discriminant](../definitions/grh_term_disc.md) be

```math
\mathfrak d_S(\gamma)=D_{\varrho+1}\overline{D_{\varrho+1}}-N^2D_\varrho\overline{D_\varrho}.
```

Assume that for every $`u\in U`$ and every $`u'\in U`$, the equality $`u\gamma=\gamma u'`$ implies $`\chi_S(u)=\chi_S(u')`$. Assume also that $`\mathfrak d_S(\gamma)=0`$. Then there exists $`j\in\{0,\ldots,\varrho+1\}`$ such that all of the following hold.

- There is a single $`c\in E`$ with $`c\bar c=1`$ such that for every $`a\in I`$ with $`j\le a`$, there exist $`x,y\in E^I`$ satisfying $`\sum_{b\in I}x_bf_b=\sum_{b\in I}y_b\gamma f_b`$, $`x_a=c`$, $`y_a=1`$, and $`x_b=y_b=0`$ for every $`b\in I`$ with $`b>a`$.
- $`D_j\ne0`$.
- $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$.

In particular, this $`j`$ is at most $`\varrho`$.

## Proof

Write $`F`$ for the matrix with columns $`f_a`$, $`Z=Z(\gamma)`$, and $`\mathbf e_\varrho`$ for the last standard coordinate vector of $`E^I`$. Choose the least $`j\in\{0,\ldots,\varrho+1\}`$ for which $`\gamma`$ is [in normal form from index](../definitions/grh_is_normal_form.md) $`j`$, meaning the first condition of the conclusion. Such an index exists because at $`j=\varrho+1`$ the condition on frame indices is vacuous and one can take $`c=1`$.

We first show that if $`Fx=\gamma Fy`$ and $`y_b=0`$ for all $`b\ge j`$, then $`x=y=0`$. Proceed downwards through $`I`$. At index $`a`$, assume that both vectors vanish above $`a`$. If $`y_a\ne0`$, then $`a< j`$. Dividing both vectors by $`y_a`$ gives a common flag vector at $`a`$ with leading coefficients $`c=x_a/y_a`$ and $`1`$. By the [propagation of common flag vectors under character agreement](grh_gap_has_common_flag_vector_of_le.md), character agreement implies $`c\bar c=1`$ and gives a common flag vector with these same leading coefficients at every index $`b\ge a`$. This makes $`a`$ a normal-form index, contradicting the choice of $`j`$. Hence $`y_a=0`$. Applying the same propagation to the original pair at $`a`$ gives $`x_a\bar x_a=y_a\bar y_a=0`$. Since $`E`$ is a field and conjugation is an involution, $`x_a=0`$. This completes the descending induction.

Fix an infinite place $`v`$ and its chosen embedding $`\Phi_v`$. We will use [the norm identity for the middle component of a transformed frame vector](grh_norm_sq_middle_part_eq.md) in the following form. If $`Zy=d\mathbf e_\varrho`$ and $`t=\gamma Fy`$, then

```math
N\sum_{i\in\kappa}|\Phi_v(t_i)|^2
=|\Phi_v(d)|^2-\bigl(N|\Phi_v(y_\varrho)|\bigr)^2,
```

where $`t_i`$ are the $`X_0`$ coordinates of $`t`$. If this quantity is at most zero, the same lemma gives $`x\in E^I`$ with $`Fx=t`$.

Suppose $`D_j=0`$. By [the determinant formula for the padded leading matrix](grh_det_padded_leading.md), the matrix obtained from $`Z`$ by replacing the rows with index at least $`j`$ by the corresponding rows of the identity has determinant zero. It therefore has a nonzero kernel vector $`y\in E^I`$. The row equations give $`(Zy)_a=0`$ for $`a< j`$ and $`y_a=0`$ for $`a\ge j`$. We claim that $`Zy=0`$. This already follows from the row equations if $`j=\varrho+1`$. For $`j\le\varrho`$, let $`w\in E^I`$ be arbitrary. Let $`c`$ be the common norm-one coefficient for $`\gamma`$ from index $`j`$. For each $`a\ge j`$, take witnesses $`X,Y`$ with $`FX=\gamma FY`$ and $`(X_a,Y_a)=(c,1)`$. Set $`X'=\bar cY`$ and $`Y'=\bar cX`$. Then $`FX'=\bar cFY=\gamma^{-1}FY'`$, and both vectors still vanish above $`a`$. Their entries at $`a`$ are $`(\bar c,\bar c c)=(\bar c,1)`$. The same $`\bar c`$ works for every $`a`$ and satisfies $`\bar c\,\overline{\bar c}=1`$, so $`\gamma^{-1}`$ is in normal form from index $`j`$. Thus [matching frame images with prescribed tail coefficients](grh_exists_frame_image_eq_of_is_normal_form.md) applied to $`\gamma^{-1}`$ and $`\bar w`$ shows that there are $`p,q\in E^I`$ such that $`Fp=\gamma^{-1}Fq`$ and $`q_a=\overline{w_a}`$ for $`a\ge j`$. The Hermitian Gram matrix $`J`$ of $`h`$ satisfies $`\gamma^*J=J\gamma^{-1}`$, so

```math
Z(\gamma)^*=(F^*J\gamma F)^*=F^*J\gamma^{-1}F=Z(\gamma^{-1}).
```

Here $`*`$ denotes conjugate transpose. By [the frame-product vector formula for equal frame images](grh_frame_products_mul_vec_of_frame_image_eq.md) for $`\gamma^{-1}`$, the vector $`Z^*q`$ is supported at $`\varrho`$. Since $`y_\varrho=0`$, and since $`Zy`$ vanishes below $`j`$, we obtain

```math
w^{\mathsf T}Zy=q^*Zy=(Z^*q)^*y=0.
```

Taking $`w`$ to be each standard coordinate vector proves the claim. Now apply the norm identity with $`d=0`$. Its right-hand side is at most zero, so there is an $`x`$ with $`Fx=\gamma Fy`$. The descending induction then forces $`y=0`$, a contradiction. Thus $`D_j\ne0`$.

Finally, suppose $`j=\varrho+1`$. The cofactor identity gives $`y\in E^I`$ such that $`Zy=D_{\varrho+1}\mathbf e_\varrho`$ and $`y_\varrho=D_\varrho`$. At the chosen complex embedding, the CM involution acts as complex conjugation. Indeed, the embedding and its complex conjugate agree on the totally real subfield and are distinct extensions to its totally imaginary quadratic extension $`E`$. Applying $`\Phi_v`$ to $`\mathfrak d_S(\gamma)=0`$ therefore gives

```math
|\Phi_v(D_{\varrho+1})|^2=N^2|\Phi_v(D_\varrho)|^2.
```

The norm identity now has right-hand side zero and gives $`x`$ with $`Fx=\gamma Fy`$. For $`j=\varrho+1`$ the condition that $`y`$ vanish at indices at least $`j`$ is vacuous, so the descending induction yields $`y=0`$. The equation for $`Zy`$ then gives $`D_{\varrho+1}=0`$, contradicting $`D_j\ne0`$. Hence $`j\le\varrho`$. Both sides of the required equivalence are false because $`j\le\varrho`$ and $`\mathfrak d_S(\gamma)=0`$, so this $`j`$ has the stated level.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeEnergy.lean#L67-L82)

```lean
/-- If γ satisfies `Filling.CharsAgree` (the finite characters agree on 𝖴 ∩ γ𝖴γ⁻¹) and 𝗀(γ) = 0,
then γ has level j, in the sense of `Filling.HasLevel`, for some j ≤ ϱ.

Agreeing characters force shared vectors up the flag. -/
lemma Filling.CharsAgree.exists_hasLevel {γ} (hr : S.CharsAgree γ) (h : S.termDisc γ = 0) : ∃ j,
  S.HasLevel j γ := (exists_minimal_of_wellFoundedLT (IsNormalForm ·.1 γ) ⟨⊤, 1, by simp; lia⟩).imp
  fun j m ↦ have M x y (e : frameImage 1 *ᵥ x = frameImage γ.1.1 *ᵥ y) (z : ∀ i, j ≤ i.castSucc →
    y i = 0) : ∀ a, x a = 0 ∧ y a = 0 :=
    WellFoundedGT.fix fun a _ ↦ by grind [IsNormalForm, Minimal, star_one, star_eq_zero,
    fun s ↦ hasCommonFlagVector_of_le hr a (s⁻¹ * x a) (s⁻¹ * y a) ⟨s⁻¹ • x, s⁻¹ • y, by aesop⟩]
  (fun d ↦ ⟨m.1, d, iff_of_false ((exists_mulVec_eq_single_det (S.frameProducts γ)).elim fun y a e ↦
    d (last_le_iff.1 e ▸ (by grind [frameDisc, star_eq_zero, (norm_sq_middle_part_eq a.1 rfl).2
    _, by simpa using congr(‖Φ ofNonempty $(sub_eq_zero.1 h)‖)] : (S.frameProducts γ).det = 0)))
    (· h)⟩) ((exists_mulVec_eq_zero_iff.2 ∘ det_paddedLeading.trans).mt fun ⟨y, Z⟩ ↦ by
  simp [funext_iff, paddedLeading, (of _).mulVec_apply_eq_sum, ← mulVec_apply_eq_sum] at Z
  grind [sq_nonneg, by simpa using (norm_sq_middle_part_eq (D := 0) (.trans (dotProduct_eq_zero
    (S.frameProducts γ *ᵥ y) fun w ↦ (exists_frameImage_eq_of_isNormalForm m.1.inv (star w)).elim
    fun _ ⟨_, _, e⟩ ↦ by grind [dotProduct, Pi.star_apply, star_star, Finset.sum_eq_zero, by
    simpa [star_mulVec_dotProduct] using congr(star $(frameProducts_mulVec_of_frameImage_eq e) ⬝ᵥ
      y)]) (by simp)) rfl).2 ofNonempty])
```
