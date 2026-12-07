---
type: lemma
title: "Shared frame combinations at level j have no e*-part and small X0-part"
status: draft
source:
  kind: note
depends_on: [grh_exists_frame_image_eq_of_is_normal_form, grh_frame_products_mul_vec_of_frame_image_eq, grh_frame_image_one_mul_vec, grh_det_padded_leading, grh_norm_sq_middle_part_eq]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_g_2, grh_filling_has_level, grh_frame_products, grh_padded_leading, grh_frame_image, grh_is_normal_form]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.HasLevel.middle_shared_vector_le"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "55-61"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding](../definitions/grh_cm_type_2.md) $`\Phi_v`$ for each infinite place $`v`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`S`$ a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$. Use the basis $`(e_a)_{a<\varrho}`$, $`(x_i)_{i\in\kappa}`$, $`z`$, $`(e^*_a)_{a<\varrho}`$. Let $`j\in\{0,\dots,\varrho+1\}`$ and let $`\gamma`$ be in the [unitary group](../definitions/grh_filling_g_2.md) $`G_S(E)`$ and [have level](../definitions/grh_filling_has_level.md) $`j`$. Let $`Z=Z(\gamma)`$ be its [frame product matrix](../definitions/grh_frame_products.md) and $`\mathrm{pad}_j(Z)`$ the [padded leading matrix](../definitions/grh_padded_leading.md). Let $`b\in\{0,\dots,\varrho\}`$ be such that $`b< j`$ implies $`b=\varrho`$. Put

```math
y=\gamma[\ast,f]\;\mathrm{col}_b\bigl(\mathrm{pad}_j(Z)^{-1}\bigr)\in E^{I_{\mathrm{Bessel}}},
```

where $`\gamma[\ast,f]`$ is the [frame image](../definitions/grh_frame_image.md) of $`\gamma`$, $`\mathrm{col}_b`$ denotes column $`b`$, and $`\mathrm{pad}_j(Z)^{-1}`$ is the inverse matrix, which exists because $`\det\mathrm{pad}_j(Z)`$ is the leading minor $`D_j\ne0`$. Then $`y_{e^*_a}=0`$ for every $`a<\varrho`$, and for every infinite place $`v`$ of $`E`$,

```math
5\sum_{i\in\kappa}|\Phi_v(y_{x_i})|^2\le1 .
```

## Proof

Write $`Z=Z(\gamma)`$ and $`P=\mathrm{pad}_j(Z)`$, both indexed by $`\{0,\dots,\varrho\}`$, and write $`c=\mathrm{col}_b(P^{-1})=P^{-1}\delta_b`$. Here $`\delta_b`$ is the $`b`$-th standard basis vector. Then $`y=\gamma[\ast,f]\,c`$. Either $`j\le b`$ or $`b< j`$, and we treat the two cases separately.

**Claim 1 (shared frame vector).** If $`j\le b`$, there is a vector $`w\in E^{\{0,\dots,\varrho\}}`$ with

```math
1[\ast,f]\,w=\gamma[\ast,f]\,(P^{-1}\delta_b)=y .
```

*Proof of Claim 1.* By condition 1 of the definition of [having level](../definitions/grh_filling_has_level.md) $`j`$, $`\gamma`$ is [in normal form from the frame index](../definitions/grh_is_normal_form.md) $`j`$. Apply [the matching of frame images with prescribed tail coefficients](grh_exists_frame_image_eq_of_is_normal_form.md) to the vector $`\delta_b`$. It gives $`w,u\in E^{\{0,\dots,\varrho\}}`$ with $`u_a=(\delta_b)_a`$ for every $`a\ge j`$ and

```math
1[\ast,f]\,w=\gamma[\ast,f]\,u .
```

By [the frame-product vector for equal frame images](grh_frame_products_mul_vec_of_frame_image_eq.md), this equality gives $`Zu=-N\,w_{\varrho}\,\delta_{\varrho}`$, where $`N`$ is the prime of $`S`$ viewed in $`E`$. We show $`Pu=\delta_b`$. Let $`a\in\{0,\dots,\varrho\}`$. If $`a< j`$, then row $`a`$ of $`P`$ is row $`a`$ of $`Z`$ by the definition of the [padded leading matrix](../definitions/grh_padded_leading.md), so $`(Pu)_a=(Zu)_a=-N w_\varrho(\delta_\varrho)_a`$. Since $`a< j\le b\le\varrho`$, we have $`a\ne\varrho`$ and $`a\ne b`$, so $`(Pu)_a=0=(\delta_b)_a`$. If $`a\ge j`$, row $`a`$ of $`P`$ is the $`a`$-th identity row, so $`(Pu)_a=u_a=(\delta_b)_a`$. Hence $`Pu=\delta_b`$.

By [the determinant of the padded leading matrix](grh_det_padded_leading.md), $`\det P=D_j`$, and condition 2 of the definition of having level $`j`$ gives $`D_j\ne0`$. So $`P`$ is invertible over the field $`E`$ with $`P^{-1}P=1`$ (the adjugate formula, Mathlib `Matrix.nonsing_inv_mul`). Therefore $`u=P^{-1}Pu=P^{-1}\delta_b`$, and $`1[\ast,f]\,w=\gamma[\ast,f]\,(P^{-1}\delta_b)`$. The right side is $`y`$ by definition. This proves Claim 1.

**Step 1 (case $`j\le b`$).** Since $`j\le b`$, Claim 1 gives a vector $`w`$ with $`1[\ast,f]\,w=y`$. By [the action of the identity matrix restricted to the frame columns](grh_frame_image_one_mul_vec.md), the vector $`1[\ast,f]\,w`$ is zero at every index of the $`\kappa`$ block and of the final ($`e^*`$) block. Hence $`y_{e^*_a}=0`$ for every $`a<\varrho`$, and $`y_{x_i}=0`$ for every $`i\in\kappa`$. For every infinite place $`v`$ we get $`5\sum_{i\in\kappa}|\Phi_v(y_{x_i})|^2=5\cdot0=0\le1`$. This proves both assertions in this case.

**Step 2 (case $`b< j`$: the column identity).** The hypothesis on $`b`$ gives $`b=\varrho`$. Since $`j\le\varrho+1`$ and $`\varrho=b< j`$, we get $`j=\varrho+1`$. Every row index $`a\in\{0,\dots,\varrho\}`$ therefore satisfies $`a< j`$. By the definition of the [padded leading matrix](../definitions/grh_padded_leading.md), $`P_{ab}=Z_{ab}`$ for all $`a,b`$, that is, $`P=Z`$.

By [the determinant of the padded leading matrix](grh_det_padded_leading.md), $`\det P`$ equals the leading principal minor $`D_j`$ of $`Z`$. Since $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$, condition 2 of that definition gives $`D_j\ne0`$. A square matrix over the field $`E`$ with nonzero determinant is invertible, and its inverse satisfies $`PP^{-1}=1`$; this is the standard adjugate formula $`P^{-1}=(\det P)^{-1}\mathrm{adj}P`$ (Mathlib `Matrix.mul_nonsing_inv`). Applying both sides to $`\delta_b`$ and using $`P=Z`$ and $`b=\varrho`$ gives

```math
Z\,c=PP^{-1}\delta_b=\delta_b=\delta_{\varrho}=1\cdot\delta_{\mathrm{top}},
```

where $`\mathrm{top}=\varrho`$ is the last index.

**Step 3 (case $`b< j`$: the norm identity).** Apply [the norm identity for the middle component](grh_norm_sq_middle_part_eq.md) to $`\gamma\in G_S(E)`$ with coefficient vector $`c`$, with $`D=1`$ and with $`t=y`$. Its first hypothesis $`Zc=D\delta_{\mathrm{top}}`$ is Step 2. Its second hypothesis $`t=\sum_{\ell}c_\ell\,\gamma f_\ell`$ holds because this sum is $`\gamma[\ast,f]\,c=y`$ by the definition of the [frame image](../definitions/grh_frame_image.md). The lemma gives $`y_{e^*_a}=0`$ for every $`a<\varrho`$, which is the first assertion. It also gives, for every infinite place $`v`$,

```math
N\sum_{i\in\kappa}|\Phi_v(y_{x_i})|^2=|\Phi_v(1)|^2-\bigl(N|\Phi_v(c_{\varrho})|\bigr)^2=1-\bigl(N|\Phi_v(c_{\varrho})|\bigr)^2\le1,
```

since $`\Phi_v(1)=1`$ and a real square is nonnegative. Here $`N`$ is the prime of the [filling datum](../definitions/grh_filling_2.md). That definition requires $`5\le N`$ in $`\mathbb R`$. Put $`s=\sum_{i\in\kappa}|\Phi_v(y_{x_i})|^2`$; then $`s\ge0`$. Hence

```math
5\,s\le N\,s\le1 .
```

This is the second assertion. Both cases are done, so the lemma holds.

## Formalization

```lean
lemma HasLevel.middle_shared_vector_le (h : S.HasLevel j γ) (b : Fin _) (hb : b.1 < j → b = 𝔰.top) :
    let y := frameImage γ.1.1 *ᵥ col (paddedLeading j (S.frameProducts γ))⁻¹ b
    (∀ a, y (eStar a) = 0) ∧ ∀ v, 5 * ∑ i, ‖Φ v (y (𝔰.indexX₀ i))‖ ^ 2 ≤ 1 :=
```
