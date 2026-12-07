---
type: definition
title: "Level-valued Poincaré series map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filling_2, grh_stably_unram, grh_type_kernel, grh_cm_type_2, grh_bessel_index, grh_frame_2, grh_space_2, grh_filling_is_admissible, grh_grading_2, grh_filling_is_bessel, grh_bessel_index_equiv, grh_is_idempotent_kernel, grh_int_gl_2, grh_to_bessel_h, grh_lat_basis, grh_kf, grh_filling_classes, grh_bessel_coord, grh_basis_scale_gl, grh_class_cutoff, grh_bessel_fn, grh_filling_h, grh_incl_h_fin, grh_formalization_conventions, grh_space_is_form, grh_space_gamma, grh_class_unip, grh_rat_embed, grh_rat_to_fin, grh_rat_to_inf, grh_terms_over, grh_filling_principal_level, grh_coset_prod_equiv]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.Fits.poincareMap"
  module: "New.Filling.PoincareSeries"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/PoincareSeries.lean"
  lines: "156-171"
---

## Statement

Let $`E`$ be a [stably unramified](../definitions/grh_stably_unram.md) CM field with a [chosen CM type](../definitions/grh_cm_type_2.md). Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, signs $`\varepsilon`$ on its [Bessel basis index set](../definitions/grh_bessel_index.md), and a [unitary sign frame](../definitions/grh_frame_2.md) $`p`$ for $`(\mathfrak s,\varepsilon)`$. Let $`S`$ be a [filling](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for this index set and these signs. Assume separately that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md).

Take archimedean parameters $`l(v)`$ and local weights $`k_w(v)`$ at the infinite places $`v`$, a [grading](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameter $`N`$, the prime of $`S`$, and $`\eta\in G_f(E,\kappa)`$, the finite adelic unitary group of the identity form on $`X_0`$. Assume the following five conditions.

1. For every infinite place $`v`$, the local Bessel system of $`S`$ at $`v`$ is [of type](../definitions/grh_filling_is_bessel.md) $`(l(v),k_w(v))`$.
2. The indexing equivalence of $`Y`$ is the shape's [standard Bessel indexing equivalence](../definitions/grh_bessel_index_equiv.md).
3. The [type kernel](../definitions/grh_type_kernel.md) $`e_{l,\varepsilon}`$ is an [idempotent kernel](../definitions/grh_is_idempotent_kernel.md).
4. There are an [integral invertible matrix](../definitions/grh_int_gl_2.md) $`k`$ reducing to the identity at every chosen place of $`S`$ and a finite idele $`u`$ for which

   $`\displaystyle x_f=u\,\eta^\sharp B^{\mathrm{lat}}_S\,k,`$

   where $`x_f`$ is the finite part of $`x`$, $`\eta^\sharp`$ is the matrix of $`\eta`$ under the [Bessel embedding](../definitions/grh_to_bessel_h.md) for $`(\mathfrak s,N)`$, and $`B^{\mathrm{lat}}_S`$ is the [lattice basis matrix](../definitions/grh_lat_basis.md) of $`S`$.
5. The element $`\eta`$ commutes with every element of $`G_f(E,\kappa)`$.

Write $`G=G_\infty\times G_f`$ for the standard adelic unitary group for these signs. The standard principal level $`K_S^{\mathrm{std}}`$ is the kernel of simultaneous reduction at the chosen places of $`S`$ on the [integral subgroup](../definitions/grh_kf.md) of $`G_f`$, in the standard orthonormal coordinates. Let $`\mathcal C_S`$ be the set of [double-coset classes](../definitions/grh_filling_classes.md) and $`I_S`$ the set of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md).

For $`g=(g_\infty,g_f)\in G`$, the archimedean frame coordinates $`y=(y_v)_v`$ are given at each infinite place $`v`$ by
```math
y_v=d_v^{-1}x_v g_v p^{-1},
```
where $`x_v`$ and $`g_v`$ are the components at $`v`$ and $`d_v`$ is the [basis scale matrix](../definitions/grh_basis_scale_gl.md) at $`v`$. Write $`\iota_f`$ for the [finite adelic inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md). With $`B=B^{\mathrm{lat}}_S`$ and $`t=\iota_f(\eta)`$, the isomorphism $`f`$ from $`G_f`$ to the filling's lattice coordinates is given for $`k\in G_f`$ by
```math
f(k)=t^{-1}B^{-1}x_f k x_f^{-1}B t.
```

For $`a=(c,i)\in\mathcal C_S\times I_S`$, write $`\beta_c`$ for the [archimedean class cutoff](../definitions/grh_class_cutoff.md), $`W_i`$ for the [full Bessel coordinate](../definitions/grh_bessel_fn.md), and $`h_c`$ for the [class representative in lattice coordinates](../definitions/grh_filling_h.md). Write $`\tau\colon[0,\infty]\to\mathbb R`$ for the conversion in item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The cut Bessel seed is
```math
W^{\mathrm{cut}}_a(g)=
\begin{cases}
\tau(\beta_c(y))\,W_i(y),
& f^{-1}\bigl(h_c^{-1}\iota_f(\eta)\bigr)\,g_f\in K_S^{\mathrm{std}},\\
0,&\text{otherwise}.
\end{cases}
```

The level-valued Poincaré series is the complex-linear map
```math
Q \colon \mathbb C^{\mathcal C_S \times I_S} \longrightarrow \mathcal F(V, e_{l,\varepsilon})^{K_S^{\mathrm{std}}}
```
from the complex coordinate space to the [forms](../definitions/grh_space_is_form.md) on $`V`$ of type $`e_{l,\varepsilon}`$ fixed by right translation by $`K_S^{\mathrm{std}}`$. It comes with the following pointwise specification for every $`\varphi\in\mathbb C^{\mathcal C_S\times I_S}`$ and every $`g\in G`$.
```math
Q(\varphi)(g)=\sum_{a\in\mathcal C_S\times I_S}\varphi(a)
\sum_{\gamma\in\Gamma_V}W_a^{\mathrm{cut}}(\gamma g).
```
Here $`Q(\varphi)(g)`$ denotes evaluation of the underlying function, and the inner sum runs over the [rational subgroup](../definitions/grh_space_gamma.md) $`\Gamma_V`$ and uses the unordered sum of item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Fix $`a=(c,i)`$. There is a finite $`M_a\ge 0`$ such that
```math
\sum_{\gamma\in\Gamma_V}|W_a^{\mathrm{cut}}(\gamma g)|\le M_a
\qquad\text{for every }g\in G.
```
Indeed, let $`G_S(E)`$ be the rational unitary group of the filling and let $`\rho(\alpha)=x^{-1}\alpha x`$ be its [rational embedding](../definitions/grh_rat_embed.md) onto $`\Gamma_V`$. For $`\alpha\in G_S(E)`$, write $`\alpha_f`$ and $`\alpha_\infty`$ for its [finite image in lattice coordinates](../definitions/grh_rat_to_fin.md) and [rescaled archimedean image](../definitions/grh_rat_to_inf.md), respectively. Since $`E`$ is stably unramified and $`S`$ is admissible, the first [uniform Bessel bound](../assets/grh_amplitude_abs_lt_top_and_cut_le.md) applies on the full side with all rational elements, both classes equal to $`c`$, and identity reduction. It gives a constant $`M_a`$ bounding, uniformly in $`z`$, the sum over $`q`$ in the set of [terms](../definitions/grh_terms_over.md) over $`(c,1,c)`$ of $`\beta_c(q_\infty^{-1}z)\prod_v\|W_v((q_\infty^{-1}z)_v)\|`$, where $`W_v`$ is the full local Bessel vector.

To apply this estimate, write $`K`$ for the [principal level in lattice coordinates](../definitions/grh_filling_principal_level.md). By the [equivalence of the principal level conditions](../assets/grh_mem_std_principal_level_iff.md) for the given fit, the finite support condition at $`\rho(\alpha)g`$ is $`b_\alpha=h_c^{-1}\alpha_f t f(g_f)\in K`$. If no $`\alpha`$ satisfies it, the seed sum vanishes. Otherwise choose one such $`\delta`$. For each supported $`\alpha`$, put $`q=\delta\alpha^{-1}`$. Then $`h_c^{-1}q_fh_c=b_\delta b_\alpha^{-1}\in K`$, so $`q`$ is a term over $`(c,1,c)`$. At $`z=\delta_\infty y`$ we have $`q_\infty^{-1}z=\alpha_\infty y`$, the frame coordinates of $`\rho(\alpha)g`$. Each local coordinate has absolute value at most the norm of its vector, and $`|\tau(\beta)|\le\beta`$ in the extended nonnegative reals for every $`\beta\in[0,\infty]`$. Thus each supported summand is bounded by the term indexed by $`q`$ in the uniform Bessel bound. The reindexing $`\alpha\mapsto\delta\alpha^{-1}`$ is injective, which proves the asserted estimate with the same $`M_a`$ for every $`g`$.

Let $`H\le\Gamma_V`$ be the image under $`\rho`$ of the [class unipotent subgroup](../definitions/grh_class_unip.md) for $`c`$. Take representatives $`r`$ for $`H\backslash\Gamma_V`$. By the [coset product bijection](../definitions/grh_coset_prod_equiv.md), every element of $`\Gamma_V`$ has a unique expression $`ur`$ with $`u\in H`$. Absolute convergence permits regrouping the seed sum as $`\sum_r F_r(g)`$, where $`F_r(g)=\sum_{u\in H}W_a^{\mathrm{cut}}(urg)`$. The triangle inequality gives
```math
\sum_r |F_r(g)|
\le \sum_r\sum_{u\in H}|W_a^{\mathrm{cut}}(urg)|
= \sum_{\gamma\in\Gamma_V}|W_a^{\mathrm{cut}}(\gamma g)|
\le M_a .
```

The seed is measurable and right $`K_S^{\mathrm{std}}`$-invariant by its formula. The coset family is countable since $`G_S(E)`$ is countable, and each $`F_r`$ is measurable as a countable sum of measurable translates. With the open level $`K_S^{\mathrm{std}}`$, the idempotent kernel of condition 3, and the bound above, the [fixed-level Poincaré series existence result](../assets/grh_exists_form_eq_tsum.md) gives a form whose underlying function is the sum of the right convolutions of the $`F_r`$ by $`e_{l,\varepsilon}`$. The [class-unipotent summation identity](../assets/grh_tsum_cut_bessel_class_unip.md) at $`rg`$ identifies $`F_r(g)`$ with the full Bessel coordinate there when the finite support condition holds, and with zero otherwise. Archimedean right translation preserves that condition. On its support the convolution integral factors over the infinite places, and the local kernel identity in condition 1 fixes each Bessel coordinate. Thus convolution fixes $`F_r`$, giving the required value of $`Q(e_a)`$ for the coordinate basis vector $`e_a`$. Extending these values complex-linearly gives the displayed formula for $`Q(\varphi)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/PoincareSeries.lean#L156-L171)

```lean
def poincareMap [StablyUnram E] :
    {Q : _ →ₗ[ℂ] levelSpace (V.formRep (typeKernel l ε)) S.stdPrincipalLevel // ∀ φ,
  (Q φ).1.1 = X.poincare φ} := by
  choose _ h using X.tsum_cutBessel_le
  choose y e using fun a ↦ let o := (cosetProdEquiv (S.classUnip a.1)).trans X.ratEquiv.1
    have e g := (o.tsum_eq (X.cutBessel a <| · * g)).symm.trans
      (o.summable_iff.2 (.of_enorm ((h a g).trans_lt (by simp)).ne)).tsum_prod
    (V.exists_form_eq_tsum (ι := Quotient _) X.3 S.stdPrincipalLevel (by fun_prop)
      (by simp_all [cutBessel, ← mul_assoc, mul_mem_cancel_right]) e (by simp) (h a · |>.trans' (by
      grw [← o.tsum_eq, ENNReal.tsum_prod', enorm_tsum_le_tsum_enorm]; rfl))).imp fun _ h g ↦
      (e g).trans (.symm (congr($h g).trans (tsum_congr fun _ ↦ by
      simp [o, tsum_cutBessel_classUnip, realConv, besselFn]
      rw [← funext (X.1 · |>.3 ..), ← integral_fintype_prod_volume_eq_prod]
      split <;> simp [realHomeo]; rfl)))
  use (basisFun ..).constr ℂ y; intro; ext
  simp [e]; erw [Submodule.coe_sum]; simp; rfl
```
