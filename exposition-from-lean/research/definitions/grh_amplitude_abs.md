---
type: definition
title: "Absolute Bessel amplitude for two filling classes"
status: draft
depends_on: [grh_class_cutoff, grh_rat_to_inf, grh_bessel_kernel, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_side_2, grh_filling_g_2, grh_haar_u, grh_filling_classes, grh_class_unip0, grh_class_unip, grh_is_box_partition, grh_bessel_coord, grh_bessel_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeAbs"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "366-367"
  statement_hash: "73e8c26196ee"
  proof_hash: "b675f4efb67e"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](grh_cm_type_2.md). Let $`\mathfrak s`$ be a [shape](grh_shape_2.md) with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Fix a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$, and a [side](grh_side_2.md) $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. Write $`J_t`$ for the Gram matrix with $`\varrho`$ hyperbolic planes, the identity on the summand indexed by $`\kappa`$, and entry $`-t`$ on the remaining line. Let $`N`$ be the prime of $`S`$. Put $`G_S(E)=U(J_N)(E)`$, the [unitary group of the filling form](grh_filling_g_2.md), using the CM involution, and $`G_\infty=\prod_{v\in V_E^\infty}U(J_1)(\mathbb C)`$. Equip $`G_\infty`$ with the product $`\mu_\infty`$ of the [Cayley-chart measures](grh_haar_u.md) $`d\mu_{J_1}`$ on the factors, with the compact-dual normalization used for the standard measure on each unitary group.

For $`c,c'\in\mathcal C_S`$ and $`\gamma\in G_S(E)`$, the absolute Bessel amplitude is the extended nonnegative real number, denoted $`A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)`$,

```math
A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)
=\int_{G_\infty}^{-}\beta_c(y)\,\beta_{c'}(y_\gamma)\,\bigl\|\mathcal K_{S,\sigma}(\gamma,y)\bigr\|_2\,d\mu_\infty(y),
\qquad y_\gamma=\gamma_\infty^{-1}y.
```

Here $`\mathcal C_S=\Gamma_f\backslash G_f/K_c`$ is the [set of classes](grh_filling_classes.md) of $`S`$ for the definite identity form on $`\kappa`$, with $`\Gamma_f`$ the image of its rational unitary group in its finite adelic unitary group $`G_f`$ and $`K_c`$ the column level of $`S`$. The map $`\gamma\mapsto\gamma_\infty`$ is the [rational-to-infinite-places homomorphism](grh_rat_to_inf.md); it applies the chosen embeddings and the prescribed diagonal conjugation at each infinite place. The function $`\beta_c`$ is the [archimedean class cutoff](grh_class_cutoff.md): the pointwise product of the chosen counting-measure cutoff for the image of the [frame-fixing subgroup](grh_class_unip0.md) $`\mathsf U^0_c(g)`$ of the [class unipotent group](grh_class_unip.md) and a chosen function that is a [box partition](grh_is_box_partition.md) for $`c`$. The latter function is arbitrary if no box partition for $`c`$ exists, by item 21 of the [total-function conventions](grh_formalization_conventions.md).

For each infinite place $`v`$, write $`I_v`$ for the coordinate index set of the local Bessel system $`S_v`$ and $`W_{v,\sigma}`$ for its Bessel function on side $`\sigma`$. With $`I_S=\prod_{v\in V_E^\infty}I_v`$ the [set of Bessel coordinate tuples](grh_bessel_coord.md), the [Bessel kernel](grh_bessel_kernel.md) belongs to $`\ell^2(I_S\times I_S;\mathbb C)`$ and has coordinates

```math
\mathcal K_{S,\sigma}(\gamma,y)_{i,j}=W_{S,\sigma}(y)_i\,\overline{W_{S,\sigma}(y_\gamma)_j},
\qquad W_{S,\sigma}(x)_i=\prod_{v\in V_E^\infty}W_{v,\sigma}(x_v)_{i_v},
```

where $`W_{S,\sigma}`$ is the [product of the local Bessel coordinates](grh_bessel_fn.md).

The same side $`\sigma`$ is used in both factors. The norm is the Euclidean norm viewed in $`[0,\infty]`$. The lower Lebesgue integral $`\int^{-}`$ is the supremum of the integrals with respect to $`\mu_\infty`$ of measurable simple functions with values in $`[0,\infty]`$ that are bounded pointwise by the displayed integrand. It is defined even when the integrand is nonmeasurable and agrees with the usual nonnegative Lebesgue integral when the integrand is measurable. Its value may be $`+\infty`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L366-L367)

```lean
/-- The integral over G_∞ of β_c(y) β_c'(γ⁻¹y) ‖W(y) ⊗ W(γ⁻¹y)^*‖, in [0, ∞], with β_c the
cutoffs `Filling.classCutoff` and W the full or cut Bessel function. -/
def amplitudeAbs := ∫⁻ y,
  S.classCutoff c y * S.classCutoff c' ((S.ratToInf γ)⁻¹ * y) * ‖S.besselKernel γ y‖ₑ
```
