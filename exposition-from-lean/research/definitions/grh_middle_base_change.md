---
type: definition
title: "Middle base-change matrix"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "middleBaseChange"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "29-29"
  statement_hash: "20ca16dd31d3"
  proof_hash: "793e14177d01"
---

## Statement

Let $`R`$ be a commutative ring with an involution $`x\mapsto\bar x`$, and let $`\mathfrak{s}`$ be a shape with a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`p\in R^\times`$, with conjugate $`\bar p`$ and inverse $`p^{-1}`$.

We write $`B^{\mathrm{lat}}(p)^{-1}|_{X_0}`$, or $`M`$ for short, for the middle base-change matrix: it has entries in $`R`$, columns indexed by $`\kappa`$, and rows indexed by the disjoint union $`\kappa\sqcup\{*\}`$. For $`i,j\in\kappa`$, with $`i`$ taken in the $`\kappa`$ row block, set

```math
M_{i,j}=\begin{cases}
\bar p & \text{if }i=j=k_0,\\
1 & \text{if }i=j\ne k_0,\\
0 & \text{if }i\ne j.
\end{cases}
```

so that the $`\kappa`$ row block is the diagonal matrix $`\mathrm{diag}_{k_0}(\bar p)`$. For the added row, set

```math
M_{*,j}=\begin{cases}
-p^{-1} & \text{if }j=k_0,\\
0 & \text{if }j\ne k_0.
\end{cases}
```

The formula depends on the shape through $`\kappa`$ and $`k_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L29-L29)

```lean
/-- The matrix whose columns are the orthonormal vectors x_i of X₀ in the basis x_i (i ≠ k₀), v,
z, where v = x_{k₀}/p̄ + z/(p p̄). -/
def middleBaseChange := (scaleAt (star p.1) 𝔰.k₀).fromRows (of fun () j ↦ ite (j = 𝔰.k₀) (-p⁻¹) 0)
```
