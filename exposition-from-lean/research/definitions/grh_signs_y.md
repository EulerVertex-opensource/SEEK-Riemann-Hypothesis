---
type: definition
title: "Signs on the basis indices of $Y_j$"
status: draft
depends_on: [grh_data_y, grh_grid_signs, grh_row_index, grh_grid_block_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.signsY"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "50-50"
  statement_hash: "bba095096c67"
  proof_hash: "16d63cf2ba99"
uses_definitions: [grh_formalization_conventions]
---

## Statement

For every parameter structure $`P`$, admissible datum $`D`$ for $`P`$, and natural number $`j`$, we write $`\epsilon_{Y_j} : Y_j \to \mathbb Z^\times`$ for the sign function defined below, where $`\mathbb Z^\times=\{-1,+1\}`$. Write $`r`$ for the row rank of $`D`$, $`m`$ for its number of theta lifts, $`t=5r`$, and $`k=\max(r+1-m,0)`$. The index set $`Y_j`$ [↗](grh_data_y.md) consists of the base block $`R=I_Y`$, the [row index set](grh_row_index.md), followed by $`j`$ disjoint copies of $`\mathrm{Fin}(t)`$, with $`\mathrm{Fin}(q)=\{0,\ldots,q-1\}`$ and $`\mathrm{Fin}(0)=\varnothing`$.

On $`Y_j=I_{\mathrm{false}}(0,j)`$, the sign is the [zero-offset grid sign](grh_grid_signs.md) $`\epsilon^0_{\mathrm{false},0,j}`$. Write $`\beta=\beta_{\mathrm{false},0,j}\colon Y_j\xrightarrow{\sim}(\mathrm{Fin}(r)\sqcup(\mathrm{Fin}(0)\times\mathrm{Fin}(t)))\sqcup(\mathrm{Fin}(j)\times\mathrm{Fin}(t))`$ for the [block numbering](grh_grid_block_equiv.md), and let $`\iota_L`$ denote the left injection at each level of the disjoint union in its target. For $`j>0`$, $`\beta`$ is chosen by cardinality alone and need not preserve the original source summands; accordingly, the sign branches of $`\epsilon_{Y_j}(x)`$ are defined strictly by the target summand of $`\beta(x)`$ rather than the source summand of $`x`$. For a target label $`n\in\mathrm{Fin}(r)`$, put $`a(n)=\max(n+1-k,0)`$, using item 7 of the [total-function conventions](grh_formalization_conventions.md). Then

```math
\epsilon_{Y_j}(x)=
\begin{cases}
(-1)^{a(n)+\min(a(n),j)}, & \beta(x)=\iota_L(\iota_L(n))\text{ with }n\in\mathrm{Fin}(r),\\
+1, & \beta(x)\text{ lies in the right summand }\mathrm{Fin}(j)\times\mathrm{Fin}(t).
\end{cases}
```

Equivalently, the sign is $`-1`$ exactly when $`\beta(x)=\iota_L(\iota_L(n))`$ for a target label $`n\in\mathrm{Fin}(r)`$ such that the integer $`n-k-j`$ is nonnegative and even, and $`+1`$ on every element mapped into $`\mathrm{Fin}(j)\times\mathrm{Fin}(t)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L50-L50)

```lean
/-- The signs on the basis indices of Y_j: −1 exactly at the i in block R with num(i) − k − j
non-negative and even, +1 elsewhere. -/
def signsY j : D.Y j → ℤˣ := D.gridSigns false 0 0 j
```
