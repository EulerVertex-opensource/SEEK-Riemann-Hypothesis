---
type: definition
title: "Doubled parameter on the index set of Y_j"
status: draft
depends_on: [grh_data_y, grh_data_phi, grh_grid_param, grh_row_index, grh_bessel_index, grh_data_shape, grh_grid_block_equiv, grh_row_parameter, grh_data_w]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.paramY"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "54-54"
  statement_hash: "4a921aa06530"
  proof_hash: "72279df51dd0"
uses_definitions: []
---

## Statement

For parameters $`P`$, data $`D`$ for $`P`$, and $`j\in\mathbb N`$, we write $`l_{Y_j}`$ for the function that assigns an integer to each infinite place of the CM field $`E`$ of $`D`$ and each index of $`Y_j`$ [↗](grh_data_y.md), using the base-row parameters and the added-block weights with a parity correction.

Set $`t=5r`$, where $`r`$ is the row rank of $`D`$, and let $`R=I_Y`$ be the [row index set](grh_row_index.md), equal to the [Bessel basis index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ of the [shape](grh_data_shape.md) of $`D`$. The domain is defined recursively by
```math
Y_0=R,\qquad Y_{n+1}=Y_n\sqcup\{0,\ldots,t-1\}.
```
Write $`\Phi=V_E^\infty`$ for the set of infinite places of $`E`$, the real-valued absolute values on $`E`$ induced by embeddings into $`\mathbb C`$. Then
```math
l_{Y_j}:\Phi\longrightarrow\bigl(Y_j\longrightarrow\mathbb Z\bigr).
```
For every $`\tau\in\Phi`$ and $`x\in Y_j`$, use the coordinates supplied by the [block numbering](grh_grid_block_equiv.md) $`\beta_{\mathrm{false},0,j}`$. A base index has coordinate $`a\in\{0,\ldots,r-1\}`$; an added-block index has coordinates $`(\ell,b)`$ with $`0\leq\ell< j`$ and $`0\leq b< t`$. Define
```math
\delta_j=\begin{cases}1,&j\text{ is odd},\\0,&j\text{ is even},\end{cases}
```
and
```math
l_{Y_j}(\tau)(x)=
\begin{cases}
2l^{\mathrm{row}}_\tau(a)-\delta_j,&x\text{ has base coordinate }a,\\
t-1-2w_{\ell+1}(\tau)-2b-\delta_j,&x\text{ has added-block coordinates }(\ell,b).
\end{cases}
```
Here $`l^{\mathrm{row}}_\tau`$ is the [row parameter](grh_row_parameter.md) and $`w_n(\tau)`$ is the [weight at an infinite place](grh_data_w.md). All arithmetic in the displayed values is in $`\mathbb Z`$, with the natural-number coordinates and $`t`$ viewed as integers; subtraction there is not truncated. Block labels $`\ell`$ start at zero, so the weight used in block $`\ell`$ is $`w_{\ell+1}(\tau)`$. Equivalently, $`l_{Y_j}(\tau)=l^{0}_{\mathrm{false},0,j}(\tau)`$, the [doubled Harish–Chandra parameter at the grid node](grh_grid_param.md) $`(\mathrm{false},0,j)`$ with offset $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L54-L54)

```lean
def paramY j : D.Φ → D.Y j → ℤ := D.gridParam false 0 0 j
```
