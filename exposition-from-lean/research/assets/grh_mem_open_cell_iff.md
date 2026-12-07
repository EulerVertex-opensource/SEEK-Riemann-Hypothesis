---
type: lemma
title: "Open-cell membership is equivalent to positivity of the real Gram discriminant"
status: draft
source:
  kind: note
depends_on: [grh_gram_disc_real_eq]
uses_definitions: [grh_shape_open_cell, grh_gram_disc_real, grh_corner_defect]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_openCell_iff"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "60-61"
  statement_hash: "446b26e86025"
  proof_hash: "1d1d8ff050f3"
---

## Statement

Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. For every complex matrix $`Z`$ with rows and columns indexed by $`\{0,\ldots,\rho\}`$, let $`D_\rho(Z)`$ be the determinant of its upper-left $`\rho\times\rho`$ submatrix, with the empty determinant equal to $`1`$. Let $`\mathfrak d_1`$ be the [real Gram discriminant](../definitions/grh_gram_disc_real.md),

```math
\mathfrak d_1(Z)=|\det Z|^2-|D_\rho(Z)|^2.
```

Let $`\mathbb D_{\mathfrak{s}}`$ be the [open cell](../definitions/grh_shape_open_cell.md), the set of invertible matrices of this size whose inverse has last diagonal entry of modulus strictly less than $`1`$. Then

```math
Z\in\mathbb D_{\mathfrak{s}}\quad\Longleftrightarrow\quad 0<\mathfrak d_1(Z).
```

## Proof

If $`\det Z=0`$, then $`Z`$ is outside $`\mathbb D_{\mathfrak{s}}`$ by its defining invertibility condition. The formula for the real Gram discriminant gives $`\mathfrak d_1(Z)=-|D_\rho(Z)|^2\le 0`$, so both sides of the equivalence are false.

Suppose $`\det Z\ne 0`$ and set $`r=|(Z^{-1})_{\rho,\rho}|`$. Then $`Z\in\mathbb D_{\mathfrak{s}}`$ if and only if $`r<1`$. The [factorization of the real Gram discriminant by the inverse corner](grh_gram_disc_real_eq.md), with the [corner defect](../definitions/grh_corner_defect.md) $`1-|\xi(Z)|^2`$ unfolded, gives

```math
\mathfrak d_1(Z)=|\det Z|^2(1-r^2)=|\det Z|^2(1+r)(1-r).
```

Since $`\det Z\ne 0`$, the factor $`|\det Z|^2`$ is strictly positive. Since $`r\ge 0`$, the factor $`1+r`$ is also strictly positive. Thus $`\mathfrak d_1(Z)>0`$ if and only if $`1-r>0`$, which is exactly $`r<1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L60-L61)

```lean
lemma mem_openCell_iff :
  Z ∈ openCell ↔ 0 < gramDiscReal Z := by by_cases Z.det = 0 <;> simp_all [↓gramDiscReal_eq]
```
