---
type: definition
title: "Frame Submatrix of the Split Gram Product"
status: draft
depends_on: [grh_bessel_index, grh_bessel_frame, grh_shape_2, grh_middle_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.Form.frameGram"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "152-153"
  statement_hash: "c732fd3b452d"
  proof_hash: "c023b57681b4"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring. A [shape](grh_shape_2.md) $`\mathfrak{s}`$ consists of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`\mathrm{Fin}\,n=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}\,0=\varnothing`$. Let $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$ be the [middle index set](grh_middle_index.md) and let $`I_{\mathrm{Bessel}}=\mathrm{Fin}\,\varrho\sqcup(I_{\mathrm{mid}}\sqcup\mathrm{Fin}\,\varrho)`$ be the [full basis index set](grh_bessel_index.md). The index $`z`$ is the image in $`I_{\mathrm{Bessel}}`$ of $`*\in I_{\mathrm{mid}}`$. The [Bessel frame](grh_bessel_frame.md) $`f\colon\mathrm{Fin}(\varrho+1)\to I_{\mathrm{Bessel}}`$ sends each $`i<\varrho`$ to $`i`$ in the left copy of $`\mathrm{Fin}\,\varrho`$ and sends $`\varrho`$ to $`z`$. The distinguished index $`k_0`$ is part of the shape data and does not enter the formula.

Given any matrix $`T\in R^{I_{\mathrm{mid}}\times I_{\mathrm{mid}}}`$, its [split Gram matrix](grh_split_gram.md) on $`I_{\mathrm{Bessel}}`$, in the order left, middle, right, is

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix},
```

where $`I_\varrho`$ is the identity matrix on $`\mathrm{Fin}\,\varrho`$ and each zero block has the dimensions prescribed by its index sets. For any $`\gamma\in R^{I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}}`$, we write $`Z_T(\gamma)=(J_T\gamma)[f,f]`$ for the matrix over $`R`$ with both rows and columns indexed by $`\mathrm{Fin}(\varrho+1)`$ whose entries are

```math
Z_T(\gamma)_{ij}=(J_T\gamma)_{f(i),f(j)}=\sum_{b\in I_{\mathrm{Bessel}}}(J_T)_{f(i),b}\,\gamma_{b,f(j)}.
```

When $`\varrho=0`$, the frame consists of $`z`$ alone and the result is a $`1\times1`$ matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L152-L153)

```lean
/-- For a square matrix γ on the whole space with Gram matrix J, the submatrix of Jγ on the
frame indices: Z(γ) = (h(f_j, γf_l)). -/
def Shape.Form.frameGram (γ : Matrix 𝔰.BesselIndex _ R) :=
  (T.splitGram * γ).submatrix 𝔰.besselFrame 𝔰.besselFrame
```
