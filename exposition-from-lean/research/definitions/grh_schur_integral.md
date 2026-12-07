---
type: definition
title: "Schur integral for the cut Bessel functions"
status: draft
depends_on: [grh_box_cutoff, grh_schur_weight, grh_filling_classes, grh_haar_u, grh_class_cutoff, grh_boxed_points, grh_is_box_partition, grh_frame_box, grh_box_size, grh_in_cut, grh_rat_to_inf, grh_frame_cols, grh_frame_volume, grh_bessel_fn]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.schurIntegral"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "114-115"
  statement_hash: "668e33085c75"
  proof_hash: "bf36a2610282"
uses_definitions: [grh_class_unip0, grh_formalization_conventions]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs and finite index set $`\kappa`$, and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$, with scale $`b`$ and level $`N`$. Put $`k=|\kappa|`$ and $`n=\varrho+1`$. Write $`\mathcal C_S`$ for the [double-coset set](grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ of the standard definite unitary space on $`\kappa`$, with $`\Gamma_f`$ the image of its rational unitary group in the finite adelic group $`G_f`$ and $`K_c`$ the column level of $`S`$. For $`c\in \mathcal C_S`$, then $`c'\in \mathcal C_S`$, and then $`\gamma'\in G(E)`$, we define an element $`I^{\mathrm{Sch}}_{c,c'}(\gamma')`$ of $`[0,\infty]`$, the Schur integral. Here $`G(E)`$ is the unitary group over $`E`$ for the form with $`\varrho`$ hyperbolic pairs, the identity on $`X_0`$, and entry $`-N`$ on the line spanned by the distinguished vector $`z`$.

Let $`V_E^\infty`$ be the set of infinite places of $`E`$ and $`Y=\prod_{v\in V_E^\infty}G_1`$, where $`G_1=U(J_1)`$ is the complex unitary group for the corresponding form with entry $`-1`$ on $`z`$. Equip $`Y`$ with the product measure $`\mu`$ whose factor on each copy of $`G_1`$ is the compact-dual Haar measure $`\mu_{J_1}`$, the [Cayley-chart measure](grh_haar_u.md) fixed on $`G_1`$. At each $`v\in V_E^\infty`$, the filling $`S`$ supplies a local Bessel system $`S_v`$. In the notation for the [local Bessel coordinates](grh_bessel_fn.md), $`I_v`$ is the finite nonempty coordinate set of $`S_v`$, and $`W_v^{\mathrm{cut}}\colon G_1\to\mathbb C^{I_v}`$ is its continuous cut map, with the Euclidean norm on the target. Let $`\beta_d^0`$ be the [boxed cutoff](grh_box_cutoff.md): the [class cutoff](grh_class_cutoff.md) $`\beta_d`$ on the set $`G_\infty^{\mathrm{box}}`$ of [boxed points](grh_boxed_points.md) and zero elsewhere. For each class $`d\in\mathcal C_S`$, the two factors of $`\beta_d=\chi_d\,\omega_d`$ are functions from $`Y`$ to $`[0,\infty]`$. Let $`g_0`$ and $`g_1`$ be the two level primes of $`S`$ and put $`g=g_0g_1`$. The first is a chosen measurable cutoff for the [subgroup](grh_class_unip0.md) $`\mathsf U_d^0(g)`$ of the level unipotent group of class $`d`$ consisting of the elements that fix each of $`e_1,\ldots,e_\varrho,z`$. Its normalization is $`\sum_{u\in\mathsf U_d^0(g)}\chi_d(u_\infty y)=1`$ for every $`y\in Y`$, where $`u_\infty`$ is the tuple of rescaled images of $`u`$ at infinity. By item 21 of the [total-function conventions](grh_formalization_conventions.md), the choice of $`\omega_d`$ gives a [box partition](grh_is_box_partition.md) for $`d`$ if one exists and an unspecified function $`Y\to[0,\infty]`$ otherwise. The Schur integral is defined in both cases. A tuple belongs to $`G_\infty^{\mathrm{box}}`$ exactly when each coordinate $`y_v`$ belongs to the [frame box](grh_frame_box.md) $`\mathrm{Box}(b^{2n^2})`$, whose radius is the [box size](grh_box_size.md) $`b^{2n^2}`$, and lies in the [Bessel size cutoff](grh_in_cut.md) for $`b`$.

For $`y\in Y`$, set $`y^\ast=\gamma'^{-1}_\infty y`$, with multiplication coordinatewise. Here $`\gamma'_\infty`$ is the [tuple of rescaled images](grh_rat_to_inf.md) of the rational unitary element $`\gamma'`$ at the infinite places. Write $`F=[e_1,\ldots,e_\varrho,z]`$ for the [matrix of the frame](grh_frame_cols.md) and put $`\Delta_{\mathrm{fr}}(g)=|\det(((1-J_1)F)^\dagger g^{-1}F)|`$ for $`g\in G_1`$, the [frame volume](grh_frame_volume.md), where $`\dagger`$ denotes conjugate transpose. Let $`\mathsf w^{\mathrm{Sch}}_{c',\gamma'}(y)`$ be the [Schur weight](grh_schur_weight.md)

```math
\mathsf w^{\mathrm{Sch}}_{c',\gamma'}(y)=\beta_{c'}^0(y^\ast)\prod_{v\in V_E^\infty}\max\!\left(\left(\frac{\Delta_{\mathrm{fr}}(y_v)}{\Delta_{\mathrm{fr}}(y_v^\ast)}\right)^{k+n},0\right).
```

The quotient uses real division as in item 2 of the [total-function conventions](grh_formalization_conventions.md), and each factor $`\max(\cdot,0)`$ is viewed in $`[0,\infty]`$. The defining formula is

```math
I^{\mathrm{Sch}}_{c,c'}(\gamma')=
\int_Y^- \beta_c^0(y)\left(\prod_{v\in V_E^\infty}\|W_v^{\mathrm{cut}}(y_v)\|_e^2\right) \mathsf w^{\mathrm{Sch}}_{c',\gamma'}(y)\,d\mu(y).
```

Here $`\|\cdot\|_e`$ is the Euclidean norm viewed in $`[0,\infty]`$, and $`\int^-`$ denotes the lower Lebesgue integral, allowing the value $`+\infty`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L114-L115)

```lean
/-- The integral over y of β⁰_c(y)·∏_v‖W_v(y_v)‖² times the weight `Filling.schurWeight` at (y,
γ⁻¹y), with β⁰ the truncated cutoff `Filling.boxCutoff`; used in Schur's test. -/
noncomputable def schurIntegral := ∫⁻ y,
  S.boxCutoff c y * (∏ v, ‖(S.besselSys v).W .cut (y v)‖ₑ ^ 2) * S.schurWeight c' γ' y
```
