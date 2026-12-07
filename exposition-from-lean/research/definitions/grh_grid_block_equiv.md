---
type: definition
title: "Bijection for the block indices of a grid node"
status: draft
depends_on: [grh_grid_index, grh_equiv_sum, grh_grid_number, grh_data_2, grh_block_index, grh_row_index, grh_basis_number]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridBlockEquiv"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "28-28"
  statement_hash: "3bee1f32422a"
  proof_hash: "40661e685853"
uses_definitions: []
---

## Statement

For $`j\in\mathbb N`$, parameters $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, $`z\in\{\mathrm{false},\mathrm{true}\}`$, and $`i\in\mathbb N`$, let $`r`$ be the row rank of $`D`$, put $`t=5r`$, and let $`b=0`$ for $`z=\mathrm{false}`$ and $`b=1`$ for $`z=\mathrm{true}`$. Write $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$, and let $`\sqcup`$ denote the tagged disjoint union. The subtraction $`t-b`$ is natural-number subtraction, meaning $`\max(t-b,0)`$. We write $`\beta_{z,i,j}`$ for the bijection

```math
\beta_{z,i,j}\colon I_z(i,j)\;\xrightarrow{\sim}\;
\bigl(\mathrm{Fin}(r+b)\sqcup(\mathrm{Fin}(i)\times\mathrm{Fin}(t+b))\bigr)
\sqcup(\mathrm{Fin}(j)\times\mathrm{Fin}(t-b)).
```

For sets $`S,T`$, write $`S\sqcup T^{\sqcup k}`$ for [the set](grh_block_index.md) $`S`$ with $`k`$ copies of $`T`$ adjoined, defined by $`S\sqcup T^{\sqcup 0}=S`$ and $`S\sqcup T^{\sqcup(k+1)}=(S\sqcup T^{\sqcup k})\sqcup T`$. With $`I_Y`$ the [row index set](grh_row_index.md) and $`\{*\}`$ a one-point set, the source, the [index set of the grid node](grh_grid_index.md) $`(z,i,j)`$, is

```math
\Bigl(\bigl(I_Y\sqcup\{*\}^{\sqcup b}\bigr)\sqcup\mathrm{Fin}(t+b)^{\sqcup i}\Bigr)\sqcup\mathrm{Fin}(t-b)^{\sqcup j}.
```

Let $`\beta_z\colon I_Y\sqcup\{*\}^{\sqcup b}\xrightarrow{\sim}\mathrm{Fin}(r+b)`$ be the [grid numbering](grh_grid_number.md). For false, $`\beta_z`$ is the [chosen numbering](grh_basis_number.md) $`\beta`$ of $`I_Y`$, a bijection chosen using the equality $`|I_Y|=r`$. For true, it sends each index of $`I_Y`$ to its basis number in $`\mathrm{Fin}(r+1)`$ and sends the added singleton index to $`r`$.

For a bijection $`\nu\colon S\xrightarrow{\sim}A`$, let $`E_{k,T}(\nu)\colon S\sqcup T^{\sqcup k}\xrightarrow{\sim}A\sqcup(\mathrm{Fin}(k)\times T)`$ denote the [chosen bijection for iterated disjoint unions](grh_equiv_sum.md). At $`k=0`$, its forward map sends $`s`$ to the left injection of $`\nu(s)`$, and its inverse applies $`\nu^{-1}`$ on that summand. At $`k+1`$, it is an arbitrary bijection chosen (by cardinality equality, using the bijection at $`k`$ and the identity $`|A|+k|T|+|T|=|A|+(k+1)|T|`$) without requiring preservation of the source summands.

The defining formula is

```math
\beta_{z,i,j}
=E_{j,\mathrm{Fin}(t-b)}\bigl(E_{i,\mathrm{Fin}(t+b)}(\beta_z)\bigr).
```

Accordingly, when $`i=j=0`$ the bijection $`\beta_{z,0,0}`$ maps the base summand $`I_Y\sqcup\{*\}^{\sqcup b}`$ via $`\beta_z`$ into the target summand $`\mathrm{Fin}(r+b)`$, whereas when $`i>0`$ or $`j>0`$ it is an arbitrary chosen bijection and need not map the original source summands to the corresponding target summands; downstream definitions (such as the [signs](grh_signs_y.md) on $`Y_j`$) branch on the target summand of $`\beta_{z,i,j}(x)`$ rather than on the source summand of $`x`$.

Its forward map and inverse are those of the resulting outer bijection, and its two inverse laws assert that the two composites are the identities on the source and target, respectively.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L28-L28)

```lean
/-- A bijection listing the indices of node (i, j) of grid z: r + z base indices, i blocks of
size t + z, j blocks of size t − z (z = 0 or 1). -/
def gridBlockEquiv {z i} := show D.GridIndex z i j ≃ _ from equivSum (equivSum (D.gridNumber z) i) j
```
