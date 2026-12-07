---
type: definition
title: "The lattice basis matrix of a filling"
status: draft
depends_on: [grh_bessel_lattice_basis, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_bessel_index, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.latBasis"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "192-192"
  statement_hash: "f8db74cf3e8d"
  proof_hash: "2f57d32dc63e"
uses_definitions: []
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), let $`\mathfrak s`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. We write $`B^{\mathrm{lat}}`$ for the lattice basis matrix of $`S`$: the invertible matrix over the finite adeles $`\mathbb A_{E,f}`$, indexed by the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, given by the [Bessel lattice basis matrix](grh_bessel_lattice_basis.md) $`B^{\mathrm{lat}}(p)`$ with $`p=\bar\pi\in\mathbb A_{E,f}^\times`$, the finite-adelic unit specified by the filling datum $`S`$.

**Definition.**

```math
B^{\mathrm{lat}} := B^{\mathrm{lat}}(\bar\pi)\in \mathrm{GL}_I(\mathbb A_{E,f}),\qquad I=\{0,\ldots,\varrho-1\}\sqcup\big((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}\big).
```

The index set is $`I=I_{\mathrm{Bessel}}`$, with [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. The ring $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$, built from $`\mathcal O_E`$ and $`E`$, and it carries the involution $`a\mapsto a^\star`$ induced by CM conjugation.

Generic construction. Let $`R`$ be a commutative ring with involution $`r\mapsto r^\star`$ and $`p\in R^\times`$. Then $`B^{\mathrm{lat}}(p)\in \mathrm{GL}_I(R)`$ has underlying matrix

```math
\mathrm{diag}(1_\varrho,\ X_p,\ 1_\varrho),\qquad X_p=\begin{pmatrix}D_p&0\\ r_p&1\end{pmatrix}.
```

Here $`D_p=\mathrm{diag}(d_k)_{k\in\kappa}`$ with $`d_{k_0}=(p^{-1})^\star`$ and $`d_k=1`$ for $`k\neq k_0`$. The row $`r_p`$ has $`(r_p)_{k_0}=(pp^\star)^{-1}`$ and $`(r_p)_k=0`$ for $`k\ne k_0`$.

The inverse matrix is $`\mathrm{diag}(1_\varrho,Y_p,1_\varrho)`$ with

```math
Y_p=\begin{pmatrix}\mathrm{diag}(p^\star\text{ at }k_0,\ 1\text{ elsewhere})&0\\ -p^{-1}e_{k_0}^{T}&1\end{pmatrix}.
```

The two matrices are mutually inverse.

Consequently, with $`p=\bar\pi`$, the columns of $`B^{\mathrm{lat}}`$ are the standard basis vectors, except that the $`k_0`$-th column is $`(p^\star)^{-1}e_{k_0}+(pp^\star)^{-1}z`$, where $`z`$ is the coordinate vector at the extra middle index.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L192-L192)

```lean
abbrev latBasis := besselLatticeBasis 𝔰 S.piBar
```
