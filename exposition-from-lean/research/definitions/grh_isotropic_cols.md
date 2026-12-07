---
type: definition
title: "Standard basis columns of the first block"
status: draft
depends_on: [grh_bessel_index]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.isotropicCols"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "40-40"
  statement_hash: "ebe55e52327f"
  proof_hash: "3d3366865ccd"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is a distinguished index. Write $`F=\{j\in\mathbb N:j<\varrho\}`$. The middle index set is $`\kappa\sqcup\{\ast\}`$, where $`\{\ast\}`$ is a singleton. For $`j\in F`$, write $`e_j`$ also for the index $`j`$ in the first summand of the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=F\sqcup((\kappa\sqcup\{\ast\})\sqcup F)`$. We write $`[e_1,\ldots,e_\varrho]`$ for the complex matrix with column index set $`F`$ and row index set $`I_{\mathrm{Bessel}}`$ whose entries are

```math
([e_1,\ldots,e_\varrho])_{i,j}=
\begin{cases}
1 & \text{if } i=e_j,\\
0 & \text{otherwise}.
\end{cases}
```

Thus column $`j`$ is the standard basis vector supported at the row $`e_j`$. When $`\varrho=0`$, the matrix has no columns.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L40-L40)

```lean
/-- The complex matrix whose columns are the standard basis vectors e₁, …, e_ϱ of the first
block. -/
abbrev Shape.isotropicCols := inclMatrix ℂ (.inl : _ → 𝔰.BesselIndex)
```
