---
type: definition
title: "The pair of archimedean kernels at a grid node"
status: draft
depends_on: [grh_kernel_pair, grh_grid_param, grh_grid_signs, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_block_equiv, grh_row_parameter, grh_data_w, grh_ds_kernel, grh_type_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridKernel"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "75-75"
  statement_hash: "62d8a54e0073"
  proof_hash: "ba7b6e2e1990"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. For each $`z\in\{\mathrm{false},\mathrm{true}\}`$ and each $`i,j\in\mathbb N`$, let $`E`$ be the CM field of $`D`$ and $`I=I_z(i,j)`$ the [index set of the grid node](grh_grid_index.md). Write $`\delta_{\mathrm{false}}=0`$ and $`\delta_{\mathrm{true}}=1`$, and $`[q]=\{0,\ldots,q-1\}`$ for $`q\in\mathbb N`$. Under the [block numbering](grh_grid_block_equiv.md) $`\beta_{z,i,j}`$, $`I`$ is identified with the disjoint union of $`[r+\delta_z]`$, $`[i]\times[t+\delta_z]`$, and $`[j]\times[\max(t-\delta_z,0)]`$, in that order. Here $`r`$ is the row rank of $`D`$ and $`t=5r`$.

Use the offset-zero [sign vector](grh_grid_signs.md) $`\varepsilon=\epsilon^{0}_{z,i,j}\colon I\to\mathbb Z^\times`$ and [doubled Harish–Chandra parameter](grh_grid_param.md) $`l=l^{0}_{z,i,j}\colon V_E^\infty\to\mathbb Z^I`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. On a base index $`a`$, the sign is $`(-1)^{A+\min(A,j)}`$, with $`A=\max(a+1-k,0)`$ and $`k=\max(r+1-m,0)`$, where $`m`$ is the number of theta lifts of $`D`$. The sign is $`+1`$ on both families of added blocks.

For an infinite place $`v`$, the integer $`y_v`$ at an index of $`I`$ is given in the three parts of the disjoint union by

```math
\begin{aligned}
 y_v(a)&=2\,l^{\mathrm{row}}_v(a),\\
 y_v(\ell,b)_{\mathrm{first}}&=2w_{\ell+1}(v)+t-1-2b,\\
 y_v(\ell,b)_{\mathrm{second}}&=t-1-2\bigl(w_{\ell+1}(v)+\delta_z\bigr)-2b.
\end{aligned}
```

Here $`l^{\mathrm{row}}_v`$ is the [row parameter](grh_row_parameter.md) and $`w_{\ell+1}(v)`$ is the [weight at the infinite place](grh_data_w.md) $`v`$. The block labels and positions are zero-based, and these formulas use integer arithmetic. The parameter $`l(v)`$ adds $`1`$ to every entry of $`y_v`$ when $`z=\mathrm{true}`$, subtracts $`1`$ from every entry when $`z=\mathrm{false}`$ and $`i+j`$ is odd, and equals $`y_v`$ when $`z=\mathrm{false}`$ and $`i+j`$ is even.

Let $`G_\infty(E,\varepsilon)=\prod_{v\in V_E^\infty}U(\mathrm{diag}\varepsilon)`$, with the same complex unitary group of the diagonal sign form at every infinite place. We write $`e^{+}_z(i,j)`$ and $`e^{-}_z(i,j)`$ for the members $`\mathrm{false}`$ and $`\mathrm{true}`$ of the Boolean-indexed pair of functions on this group given, for $`x=(x_v)_v\in G_\infty(E,\varepsilon)`$, by

```math
\begin{aligned}
 e^{+}_z(i,j)(x)
   &=\prod_{v\in V_E^\infty}e_{l(v)/2}(x_v),\\
 e^{-}_z(i,j)(x)
   &=\prod_{v\in V_E^\infty}e_{-l(v)/2}(x_v).
\end{aligned}
```

Here $`e_\lambda`$ is the [discrete-series kernel](grh_ds_kernel.md) on $`U(\mathrm{diag}\varepsilon)`$ with half-parameter $`\lambda`$, the local complex-valued kernel used in the [type kernel](grh_type_kernel.md) $`e_{l,\varepsilon}`$. The Boolean selecting the member of the pair is independent of the grid selector $`z`$, and both members use the same sign vector $`\varepsilon`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L75-L75)

```lean
/-- The pair of kernels `kernelPair` for the parameter and signs at the node (i, j) of grid
z. -/
def gridKernel z i j := kernelPair (D.gridParam z 0 i j) (D.gridSigns z 0 i j)
```
