---
type: definition
title: "Having level $j$ in a filling"
status: draft
depends_on: [grh_is_normal_form, grh_frame_products, grh_term_disc, grh_filling_g_2, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.HasLevel"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "92-93"
  statement_hash: "d9b3afc4b705"
  proof_hash: "c4501b169a4c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`x\mapsto\bar x`$ for its CM involution. Let $`\mathfrak{s}`$ be a shape with $`\varrho`$ hyperbolic pairs and let $`S`$ be a filling of shape $`\mathfrak{s}`$ over $`E`$. Write $`N`$ for the prime of $`S`$, viewed in $`E`$. The [unitary group](grh_filling_g_2.md) $`G_S(E)`$ preserves the Hermitian form $`h`$ whose Gram matrix consists of the $`\varrho`$ hyperbolic pairs and the middle block $`\mathrm{diag}(I_\kappa,-N)`$ on $`X_0\oplus Ez`$, where $`\kappa`$ indexes the basis of $`X_0`$.

Index the frame $`(e_0,\ldots,e_{\varrho-1},z)`$ as $`(f_i)_{i=0}^{\varrho}`$. For $`\gamma\in G_S(E)`$, let $`Z(\gamma)`$ be the matrix of [Hermitian products of the frame with its image](grh_frame_products.md), $`Z(\gamma)_{i\ell}=h(f_i,\gamma f_\ell)`$ for $`0\le i,\ell\le\varrho`$. For $`0\le m\le\varrho+1`$, let $`D_m=\Delta_{< m}(Z(\gamma))`$ be the leading principal minor of $`Z(\gamma)`$, the determinant of its upper-left $`m\times m`$ submatrix, with $`D_0=1`$. Let $`\mathfrak d_S(\gamma)`$ be the [term discriminant](grh_term_disc.md)
```math
\mathfrak d_S(\gamma)=D_{\varrho+1}\overline{D_{\varrho+1}}-N^2D_\varrho\overline{D_\varrho}\in E.
```

For $`j\in\{0,\ldots,\varrho+1\}`$ and $`\gamma\in G_S(E)`$, we say that $`\gamma`$ has level $`j`$ when all three conditions hold:

1. There exists $`c\in E`$ with $`c\bar c=1`$ such that for every $`a\in\{0,\ldots,\varrho\}`$ with $`j\le a`$, there exist coefficient vectors $`x,y\in E^{\{0,\ldots,\varrho\}}`$ satisfying

   $`\displaystyle \sum_{i=0}^{\varrho}x_i f_i=\gamma\left(\sum_{i=0}^{\varrho}y_i f_i\right),\qquad x_a=c,\qquad y_a=1,`$

   and $`x_b=y_b=0`$ for every $`b\in\{0,\ldots,\varrho\}`$ with $`b>a`$; that is, $`\gamma`$ is [in normal form from the frame index](grh_is_normal_form.md) $`j`$. At $`j=\varrho+1`$ the condition on $`a`$ is vacuous, and $`c=1`$ satisfies the remaining requirement.
2. $`D_j\ne 0`$.
3. $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne 0`$. In the given range for $`j`$, this requires $`\mathfrak d_S(\gamma)=0`$ at every level $`j\le\varrho`$ and $`\mathfrak d_S(\gamma)\ne 0`$ at level $`j=\varrho+1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L92-L93)

```lean
/-- γ has level j ≤ ϱ+1: `IsNormalForm` j holds, the leading minor D_j of Z(γ) is nonzero, and 𝗀(γ)
≠ 0 exactly when j = ϱ+1. -/
def Filling.HasLevel := IsNormalForm j.1 γ ∧ leadingMinor (S.frameProducts γ) j ≠ 0 ∧
  (𝔰.ϱ < j ↔ S.termDisc γ ≠ 0)
```
