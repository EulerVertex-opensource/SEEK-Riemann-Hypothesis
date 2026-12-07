---
type: definition
title: "The a-th Bessel frame vector under the inverse action"
status: draft
depends_on: [grh_bessel_index, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameVector"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "60-60"
  statement_hash: "8ac01ffc0717"
  proof_hash: "762aacb1a8a0"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`I_{\mathrm{Bessel}}=F\sqcup((\kappa\sqcup\{*\})\sqcup F)`$ be the [Bessel index set](grh_bessel_index.md), where $`F=\{0,\ldots,\varrho-1\}`$. The first and last summands index the two halves of the hyperbolic basis, and $`*`$ indexes $`z`$. Let $`G_1`$ be the complex unitary group of the form with $`\varrho`$ hyperbolic planes, identity Gram matrix on the summand $`X_0`$ indexed by $`\kappa`$, and Gram entry $`-1`$ at $`z`$.

For $`a\in\{0,\ldots,\varrho\}`$, let $`f_{\mathfrak s}(a)\in I_{\mathrm{Bessel}}`$ be the [Bessel frame](grh_bessel_frame.md) index: the index in the first summand corresponding to $`a`$ if $`a<\varrho`$, and the index of $`z`$ if $`a=\varrho`$. Write $`f_a`$ for the corresponding basis vector. For $`y\in G_1`$, we write $`y^{-1}f_a`$ for the vector in the complex Euclidean space $`\ell^2(I_{\mathrm{Bessel}};\mathbb C)`$ given by the $`f_{\mathfrak s}(a)`$-th column of the matrix underlying the group inverse $`y^{-1}`$. In coordinates,

```math
\bigl(y^{-1}f_a\bigr)_i=(y^{-1})_{i,f_{\mathfrak s}(a)}\qquad(i\in I_{\mathrm{Bessel}}).
```

This coordinate function is regarded as an element of the Euclidean space with its $`\ell^2`$ norm. When $`\varrho=0`$, the sole frame index selects the column for $`z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L60-L60)

```lean
/-- For y in G₁, the a-th vector y⁻¹f_a of the frame moved by y⁻¹, as a vector of the standard
Euclidean space. -/
def frameVector : EuclideanSpace ℂ 𝔰.BesselIndex := .toLp 2 (y⁻¹.1 · (𝔰.besselFrame a))
```
