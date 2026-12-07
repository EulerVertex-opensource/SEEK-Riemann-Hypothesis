---
type: lemma
title: "A link vector computing the term discriminant at level j"
status: draft
source:
  kind: note
depends_on: [grh_frame_image_mul_vec, grh_mem_link, grh_norm_sq_middle_part_eq, grh_exists_frame_image_eq_of_is_normal_form, grh_star_mul_last_eq_of_frame_image_eq]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_g_2, grh_filling_has_level, grh_link_2, grh_term_disc, grh_frame_products, grh_is_normal_form]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.HasLevel.exists_mem_link_termDisc_eq"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "167-179"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, and let $`S`$ be [filling data](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with prime $`N`$. Let $`\gamma\in G_S(E)`$ (the [unitary group of the filling form](../definitions/grh_filling_g_2.md)) and $`j\in\{0,\ldots,\varrho+1\}`$, and suppose that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$. Write $`M=\kappa\sqcup\{z\}`$ for the middle indices. Then there are $`a\in E^\kappa`$ and $`y\in E`$ such that the vector $`\bigl((a,-1),(0,y)\bigr)\in E^M\times E^M`$ lies in the [link](../definitions/grh_link_2.md) $`\mathrm{link}(\gamma)`$ and

```math
\mathfrak d_S(\gamma)=\Delta_{< j}\bigl(Z(\gamma)\bigr)\,\overline{\Delta_{< j}\bigl(Z(\gamma)\bigr)}\,\bigl(1-\bar y\,y\bigr),
```

where $`\mathfrak d_S`$ is the [term discriminant](../definitions/grh_term_disc.md), $`\Delta_{< j}`$ is the leading principal minor of size $`j`$, and $`Z(\gamma)`$ is the matrix of [frame products](../definitions/grh_frame_products.md).

## Proof

Write $`f=(e_0,\ldots,e_{\varrho-1},z)`$ for the frame, $`P=I[\ast,f]`$ for the matrix of its coordinate vectors, and $`D_\ell=\Delta_{<\ell}(Z(\gamma))`$. For $`x\in E^{\{0,\ldots,\varrho\}}`$ put $`t=\gamma Px`$, which is $`\gamma[\ast,f]x`$ by the [frame image product rule](grh_frame_image_mul_vec.md). The vector $`Px`$ has first block $`(x_0,\ldots,x_{\varrho-1})`$, middle block $`(0,x_\varrho)`$ and last block $`0`$. Hence, by the [membership criterion for the link](grh_mem_link.md) with witness $`(x_0,\ldots,x_{\varrho-1})`$, if the last block of $`t`$ vanishes and $`t_z=-1`$, then $`\bigl((a,-1),(0,y)\bigr)\in\mathrm{link}(\gamma)`$ with $`a=(t_{X_i})_{i\in\kappa}`$ and $`y=x_\varrho`$. It therefore suffices to find $`x`$ with $`t_{e_a^*}=0`$ for all $`a`$, $`t_z=-1`$ and $`\mathfrak d_S(\gamma)=D_j\overline{D_j}\,(1-\overline{x_\varrho}\,x_\varrho)`$.

Suppose first $`j=\varrho+1`$, so $`D_j=\det Z(\gamma)=:D`$, and $`D\ne0`$ because $`\gamma`$ has level $`j`$. By the adjugate column of a square matrix there is $`y`$ with $`Z(\gamma)y=D\,\delta_{\varrho}`$ and $`y_\varrho=D_\varrho`$. By [the middle part of the image of a frame vector](grh_norm_sq_middle_part_eq.md), $`t'=\gamma Py`$ satisfies $`t'_{e_a^*}=0`$ for all $`a`$ and $`-Nt'_z=D`$. Take $`x=(N/D)\,y`$. Then $`t=(N/D)\,t'`$ has vanishing last block and $`t_z=-1`$, and $`x_\varrho=ND_\varrho/D`$, so

```math
D\overline D\,\bigl(1-\overline{x_\varrho}\,x_\varrho\bigr)=D\overline D-N^2D_\varrho\overline{D_\varrho}=\mathfrak d_S(\gamma).
```

Suppose now $`j\le\varrho`$, so that $`\mathfrak d_S(\gamma)=0`$ because $`\gamma`$ has level $`j`$. The inverse $`\gamma^{-1}`$ is again [in normal form from index](../definitions/grh_is_normal_form.md) $`j`$: if $`Px=\gamma Py`$ with $`x_a=c`$, $`y_a=1`$ and $`c\bar c=1`$, then $`P(\bar cy)=\gamma^{-1}P(\bar cx)`$, with $`(\bar cx)_a=1`$ and $`(\bar cy)_a=\bar c`$. By the [solvability of frame equations in normal form](grh_exists_frame_image_eq_of_is_normal_form.md), applied to $`\gamma^{-1}`$ and the constant vector $`-1`$, there are $`x,x'`$ with $`x'_a=-1`$ for every $`a\ge j`$ and $`Px=\gamma^{-1}Px'`$. Then $`t=\gamma Px=Px'`$ has vanishing last block and $`t_z=x'_\varrho=-1`$. Finally [equality of the last coefficients' norms](grh_star_mul_last_eq_of_frame_image_eq.md), applied to $`\gamma^{-1}\in G_S(E)`$, gives $`\overline{x_\varrho}\,x_\varrho=\overline{x'_\varrho}\,x'_\varrho=1`$, so both sides of the required identity vanish.

## Formalization

```lean
lemma HasLevel.exists_mem_link_termDisc_eq (h : S.HasLevel j γ) : ∃ a y,
  (a ⊕ᵥ -1 ⊕ᵥ (0 ⊕ᵥ y) : _ → E) ∈ link γ ∧ S.termDisc γ = leadingMinor
  (S.frameProducts γ) j * star (leadingMinor (S.frameProducts γ) j) * (1 - star (y ()) * y ()) :=
```
