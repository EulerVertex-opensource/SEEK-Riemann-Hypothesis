---
type: definition
title: "Matrix of dual frame columns"
status: draft
depends_on: [grh_e_star, grh_index_x0]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.dualFrameCols"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "36-36"
  statement_hash: "c1026b63ed10"
  proof_hash: "178ddaafbf23"
---

## Statement

A shape $`\mathfrak s`$ consists of a natural number $`\varrho`$, a finite index set $`\kappa`$ for the basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\varrho-1\}`$ and let $`\{*\}`$ be a singleton. The matrix $`[e_0^*,\ldots,e_{\varrho-1}^*,x_{k_0}]`$ has complex entries, row index set $`I_{\mathrm{Bessel}}=F\sqcup((\kappa\sqcup\{*\})\sqcup F)`$, and column index set $`\{0,\ldots,\varrho\}`$. The singleton in the middle block indexes the basis vector $`z`$.

For $`a\in F`$ write $`e_a^*`$ for the index $`a`$ in the last summand, and for $`k\in\kappa`$ write $`x_k`$ for the index $`k`$ in the summand $`\kappa`$ of the middle block. In the column list, each row label denotes the standard coordinate vector at that row. Define the selected row $`r(j)`$ for each column $`j`$ by

```math
r(j)=\begin{cases}
e_j^*, & 0\le j<\varrho,\\
x_{k_0}, & j=\varrho.
\end{cases}
```

In the first case, $`j`$ is viewed as an element of $`F`$. We write $`[e_0^*,\ldots,e_{\varrho-1}^*,x_{k_0}]`$ for the matrix whose entry in row $`i\in I_{\mathrm{Bessel}}`$ and column $`j\in\{0,\ldots,\varrho\}`$ is

```math
([e_0^*,\ldots,e_{\varrho-1}^*,x_{k_0}])_{ij}=\begin{cases}
1, & i=r(j),\\
0, & i\ne r(j).
\end{cases}
```

Thus the first $`\varrho`$ columns are the standard coordinate vectors in the dual block, in increasing index order. The final column is the standard coordinate vector for $`k_0`$ in the $`X_0`$ block. When $`\varrho=0`$, the final column is the sole column.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L36-L36)

```lean
/-- The complex matrix with ϱ+1 columns: the basis vectors e*₁, …, e*_ϱ, then the chosen basis
vector of X₀ of index k₀. -/
abbrev Shape.dualFrameCols := inclMatrix ℂ (Fin.snoc eStar (𝔰.indexX₀ 𝔰.k₀))
```
