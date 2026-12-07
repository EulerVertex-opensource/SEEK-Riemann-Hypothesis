---
type: definition
title: "Schur weight with a boxed cutoff and frame-volume ratios"
status: draft
depends_on: [grh_box_cutoff, grh_rat_to_inf, grh_frame_volume, grh_shape_k, grh_shape_n, grh_filling_classes, grh_class_cutoff, grh_class_unip0, grh_class_unip, grh_is_box_partition, grh_frame_box, grh_box_size, grh_in_cut]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.schurWeight"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "107-108"
  statement_hash: "59f66fa67c13"
  proof_hash: "e1c87eca72a6"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs, finite index set $`\kappa`$ for $`X_0`$, and distinguished index $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$, with scale $`b`$ and level $`N`$. Write $`k=|\kappa|`$, $`n=\varrho+1`$, and $`V_E^\infty`$ for the set of infinite places of $`E`$. Let $`G_1`$ be the complex unitary group of the form with $`\varrho`$ hyperbolic planes, identity Gram matrix on $`X_0`$, and Gram entry $`-1`$ on $`z`$. Let $`J_1`$ be its Gram matrix in the standard basis and let $`F`$ be the matrix with columns $`e_1,\ldots,e_{\varrho},z`$. For $`g\in G_1`$, let $`\Delta_{\mathrm{fr}}(g)`$ be the [frame volume](grh_frame_volume.md)

```math
\Delta_{\mathrm{fr}}(g)=\left|\det\bigl(((I-J_1)F)^*\,g^{-1}F\bigr)\right|,
```

where $`^*`$ denotes conjugate transpose and the outer absolute value is the complex modulus.

Take $`c\in \mathcal C_S=U(X_0)(E^+)\backslash U(X_0)(\mathbb A_f)/K_c`$, the [set of classes](grh_filling_classes.md) for the standard Hermitian form on $`X_0`$, where $`K_c`$ is the column level of $`S`$. Take $`\gamma\in G(E)`$, the unitary group over $`E`$ of the form with $`\varrho`$ hyperbolic planes, identity Gram matrix on $`X_0`$, and Gram entry $`-N`$ on $`z`$. For any $`y\in\prod_{v\in V_E^\infty}G_1`$, set $`x=\gamma_\infty^{-1}y`$, using pointwise inversion and multiplication in the product group. The [rescaled archimedean image](grh_rat_to_inf.md) $`\gamma\mapsto\gamma_\infty`$ maps $`\gamma`$ diagonally into the adelic unitary group and then takes its rescaled image in $`G_1`$ at each infinite place.

Let $`\beta_c`$ be the [class cutoff](grh_class_cutoff.md) of $`c`$. This is the pointwise product of the chosen cutoff for the [frame-fixing subgroup](grh_class_unip0.md) of the [class unipotent group](grh_class_unip.md) $`\mathsf U_c`$, viewed as a subgroup of $`\mathsf U_c`$, and a function chosen to be a [box partition](grh_is_box_partition.md) for $`c`$, with an arbitrary function used for the latter factor if no such function exists. The [boxed cutoff](grh_box_cutoff.md) $`\beta_c^0(x)`$ equals $`\beta_c(x)`$ if, for every $`v\in V_E^\infty`$, $`x_v`$ lies in the [frame box](grh_frame_box.md) $`\mathrm{Box}(b^{2n^2})`$ of radius the [box size](grh_box_size.md) and $`x_v`$ lies in the [Bessel size cutoff](grh_in_cut.md) for $`b`$. It equals zero otherwise.

We write $`\mathsf w^{\mathrm{Sch}}_{c,\gamma}(y)`$ for the Schur weight, which takes values in $`[0,\infty]`$ and is defined by

```math
\mathsf w^{\mathrm{Sch}}_{c,\gamma}(y)
=\beta_c^0(x)\prod_{v\in V_E^\infty}
\max\!\left(\left(\frac{\Delta_{\mathrm{fr}}(y_v)}{\Delta_{\mathrm{fr}}(x_v)}\right)^{k+n},0\right).
```

Each quotient and natural power is computed in $`\mathbb R`$, with division by zero defined to give zero. Each factor $`\max(t,0)`$ is viewed in $`[0,\infty]`$. The finite product and multiplication by the boxed cutoff are taken in $`[0,\infty]`$, with $`0\cdot\infty=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L107-L108)

```lean
/-- The weight β⁰_c(γ⁻¹y)·∏_v (Δ(y_v)/Δ((γ⁻¹y)_v))^(k+ϱ+1) of Schur's test, with β⁰ the boxed
cutoff `Filling.boxCutoff`, Δ = `frameVolume` and k = |κ|. -/
noncomputable def schurWeight y := S.boxCutoff c ((S.ratToInf γ)⁻¹ * y) * ∏ v, .ofReal
    ((frameVolume (y v) / frameVolume (((S.ratToInf γ)⁻¹ * y) v)) ^ (𝔰.k + 𝔰.n))
```
