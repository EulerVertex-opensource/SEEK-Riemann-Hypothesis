---
type: definition
title: "Split Gram matrix with a prescribed middle block"
status: draft
depends_on: [grh_shape_2, grh_shape_form, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.Form.splitGram"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "97-98"
  statement_hash: "672c1a8cde46"
  proof_hash: "f528fb6e14fa"
---

## Statement

Let $`R`$ be a commutative ring and let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$ for the middle index set, with $`*`$ the new index from a one-point set. For any matrix $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(R)`$, that is, a [square matrix](grh_shape_form.md) over $`R`$ with rows and columns indexed by $`I_{\mathrm{mid}}`$, we write $`J_T`$ for the matrix with both rows and columns indexed by the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\mathrm{Fin}\,\varrho\sqcup(I_{\mathrm{mid}}\sqcup\mathrm{Fin}\,\varrho)`$ given, in the order first copy of $`\mathrm{Fin}\,\varrho`$, $`I_{\mathrm{mid}}`$, last copy of $`\mathrm{Fin}\,\varrho`$, by the block formula

```math
J_T=\begin{pmatrix}
0 & 0 & I_{\varrho}\\
0 & T & 0\\
I_{\varrho} & 0 & 0
\end{pmatrix}.
```

Thus $`J_T=J_{\mathrm{Fin}\,\varrho,T}`$ is the hyperbolic Gram matrix with middle block $`T`$. Here $`\mathrm{Fin}\,\varrho=\{j\in\mathbb N:j<\varrho\}`$ and $`I_{\varrho}`$ pairs equal indices in the two copies with entry $`1_R`$ and unequal indices with entry $`0_R`$. Every zero block has the row and column index sets of its position. The formula depends on $`\varrho`$, $`\kappa`$, and $`T`$. When $`\varrho=0`$, the middle block $`T`$ is the entire matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L97-L98)

```lean
/-- The Gram matrix of the whole space: ϱ hyperbolic planes, pairing e_j with e*_j by identity
blocks, together with T as the middle block on V_ϱ. -/
def Shape.Form.splitGram {𝔰 : Shape} (T : 𝔰.Form R) : Matrix 𝔰.BesselIndex 𝔰.BesselIndex R :=
  hyperbolicGram _ T
```
