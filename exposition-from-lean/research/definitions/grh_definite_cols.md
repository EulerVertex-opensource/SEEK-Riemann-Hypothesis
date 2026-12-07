---
type: definition
title: "Standard basis columns for the definite summand"
status: draft
depends_on: [grh_index_x0]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.definiteCols"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "43-43"
  statement_hash: "5673ba201d62"
  proof_hash: "2ec028722087"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with a natural number $`\varrho`$ counting the hyperbolic planes, a finite index set $`\kappa`$ for the basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\varrho-1\}`$ and let $`\{\ast\}`$ be the singleton indexing the extra middle basis vector $`z`$. The row index set is the Bessel index set, the nested disjoint union

```math
I_{\mathrm{Bessel}}=F\sqcup\bigl((\kappa\sqcup\{\ast\})\sqcup F\bigr).
```

For $`j\in\kappa`$, write $`x_j`$ also for its index in $`I_{\mathrm{Bessel}}`$, namely the element $`j`$ of the summand $`\kappa`$ inside the middle block. We write $`[x_k]_{k\in\kappa}`$ for the matrix with complex entries, rows indexed by $`I_{\mathrm{Bessel}}`$, and columns indexed by $`\kappa`$, whose entries are

```math
\bigl([x_k]_{k\in\kappa}\bigr)_{i,j}=
\begin{cases}
1 & \text{if } i=x_j,\\
0 & \text{otherwise},
\end{cases}
\qquad i\in I_{\mathrm{Bessel}},\quad j\in\kappa.
```

Thus column $`j`$ is the standard basis vector of the full coordinate space at the index of the $`j`$-th basis vector of $`X_0`$. The distinguished index $`k_0`$ is part of the shape and does not enter the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L43-L43)

```lean
/-- The complex matrix whose columns are the standard basis vectors of X₀, indexed by κ. -/
abbrev Shape.definiteCols := inclMatrix ℂ 𝔰.indexX₀
```
