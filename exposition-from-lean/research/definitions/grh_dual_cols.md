---
type: definition
title: "Standard basis columns of the last block"
status: draft
depends_on: [grh_bessel_index]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.dualCols"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "47-47"
  statement_hash: "54f25f06c15a"
  proof_hash: "aae8f7e9045e"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Put $`F=\{0,\ldots,\varrho-1\}`$, with $`F=\varnothing`$ when $`\varrho=0`$. The middle index set is $`M=\kappa\sqcup\{*\}`$, where $`\{*\}`$ is a singleton. For $`a\in F`$, write $`e_a^*`$ also for the index $`a`$ in the last summand of the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=F\sqcup(M\sqcup F)`$. We write $`[e_a^*]_{a\in F}`$ (columns in increasing order of $`a`$) for the complex matrix with row index set $`I_{\mathrm{Bessel}}`$ and column index set $`F`$ whose entries are

```math
\bigl([e_b^*]_{b\in F}\bigr)_{i,a}=\begin{cases}
1 & \text{if }i=e_a^*,\\
0 & \text{otherwise},
\end{cases}
\qquad i\in I_{\mathrm{Bessel}},\quad a\in F.
```

Equivalently, the matrix is obtained from the identity matrix on $`I_{\mathrm{Bessel}}`$ by keeping all rows and selecting column $`e_a^*`$ for each $`a\in F`$. Column $`a`$ is therefore the standard basis vector $`e_a^*`$ of the last block. When $`\varrho=0`$, the matrix has no columns.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L47-L47)

```lean
/-- The complex matrix whose columns are the standard basis vectors e*₁, …, e*_ϱ of the last
block. -/
abbrev Shape.dualCols := inclMatrix ℂ (eStar : _ → 𝔰.BesselIndex)
```
