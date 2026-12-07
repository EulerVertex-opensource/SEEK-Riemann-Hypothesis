---
type: definition
title: "Doubled Harish–Chandra parameter at a grid node"
status: draft
depends_on: [grh_data_phi, grh_hc_param_2, grh_grid_signs, grh_grid_block_equiv, grh_row_parameter, grh_data_w, grh_data_t, grh_parameters_2, grh_data_2, grh_grid_index, grh_row_index, grh_grid_number, grh_basis_number, grh_equiv_sum, grh_data_k, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridParam"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "43-46"
  statement_hash: "5fc875c94473"
  proof_hash: "559887fc4a5a"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. For a Boolean $`z`$, natural numbers $`o,i,j`$, and an infinite place $`\tau\in\Phi`$ of the CM field $`E`$ of $`D`$ (see [the infinite places](grh_data_phi.md) of $`E`$), we define an integer-valued function $`l^{o}_{z,i,j}(\tau)`$ on the [index set](grh_grid_index.md) $`I_z(i,j)`$, attached to the [sign function](grh_grid_signs.md) $`\epsilon^{o}_{z,i,j}`$. It is a [Harish-Chandra parameter](grh_hc_param_2.md) for these signs, so its integer entries represent doubled Harish–Chandra parameters.

Put $`\delta=0`$ for $`z=\mathrm{false}`$ and $`\delta=1`$ for $`z=\mathrm{true}`$. Write $`r`$ for the row rank of $`D`$, $`t=5r`$, and $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$. The index set is built from the [row index set](grh_row_index.md) $`I_Y`$ by adjoining $`\delta`$ singleton blocks, then $`i`$ blocks of size $`t+\delta`$, then $`j`$ blocks of size $`\max(t-\delta,0)`$. Use the specified [block numbering](grh_grid_block_equiv.md) $`\beta_{z,i,j}`$ to label its coordinates by the three summands of

```math
\bigl(\mathrm{Fin}(r+\delta)\sqcup(\mathrm{Fin}(i)\times\mathrm{Fin}(t+\delta))\bigr)\sqcup\bigl(\mathrm{Fin}(j)\times\mathrm{Fin}(\max(t-\delta,0))\bigr).
```

The bijection uses the [grid numbering](grh_grid_number.md) $`\beta_z`$ for the base summand, with the [chosen numbering](grh_basis_number.md) $`\beta`$ on $`I_Y`$ and label $`r`$ for the extra point when $`\delta=1`$. It uses the [chosen bijection for iterated disjoint unions](grh_equiv_sum.md) at each of the two stages that adjoin blocks. The sign at a base label $`p`$ is $`(-1)^{o+q+\min(\max(q-o,0),j)}`$, where $`q=\max(p+1-k,0)`$ and $`k=\max(r+1-m,0)`$ is the [column rank](grh_data_k.md) of $`D`$, with $`m`$ its number of theta lifts. Every coordinate in either added block summand has sign $`+1`$. These signs are units in $`\mathbb Z`$.

For $`n\in\mathbb N`$, write $`w_n(\tau)`$ for the [weight at the infinite place](grh_data_w.md) $`\tau`$. Set $`h_2=r^8`$ and $`h=2h_2`$. The weight $`w_n(\tau)`$ is $`b_1+nh+h_2`$ when $`\tau\in\mathrm{Thick}`$ and $`b_2+nh+h_2`$ otherwise. Here $`b_1=N_1\lceil (a/x)/N_1\rceil`$ and $`b_2=N_1\lceil (a/x_1)/N_1\rceil`$ are obtained by [rounding up](grh_round_up.md) $`a/x`$ and $`a/x_1`$, respectively, where $`a`$, $`x`$ and $`x_1`$ are the scales of $`D`$. With $`k`$ as above, the [row parameter](grh_row_parameter.md) $`l^{\mathrm{row}}_\tau(p)`$ for $`p\in\mathbb N`$ is

```math
l^{\mathrm{row}}_\tau(p)=\begin{cases}
\lfloor k/2\rfloor-1-p & \text{if }p+1< k,\\
h_2-w_{\max(p+2-k,0)}(\tau) & \text{if }p+1\ge k.
\end{cases}
```

For each index $`u`$, define $`y(u)`$ by its label under $`\beta_{z,i,j}`$, with arithmetic in $`\mathbb Z`$ in the values below.

```math
y(u)=\begin{cases}
2l^{\mathrm{row}}_\tau(p) & \text{if }\beta_{z,i,j}(u)\text{ is base label }p,\\
2w_{\ell+1}(\tau)+t-1-2b & \text{if }\beta_{z,i,j}(u)\text{ is }(\ell,b)\text{ in the }i\text{-block summand},\\
t-1-2\bigl(w_{\ell+1+o}(\tau)+\delta\bigr)-2b & \text{if }\beta_{z,i,j}(u)\text{ is }(\ell,b)\text{ in the }j\text{-block summand}.
\end{cases}
```

We write $`l^{o}_{z,i,j}(\tau)`$ for the function given by

```math
l^{o}_{z,i,j}(\tau)(u)=\begin{cases}
y(u)+1 & \text{if }z=\mathrm{true},\\
y(u)-1 & \text{if }z=\mathrm{false}\text{ and }j+i\text{ is odd},\\
y(u) & \text{if }z=\mathrm{false}\text{ and }j+i\text{ is even}.
\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L43-L46)

```lean
/-- Doubled parameter at node (i, j), offset o. V: ς, blocks at w_l (l ≤ i), −w_{o+l} (l ≤ j),
lowered by ½ if i+j is odd. Z: ς + ½, blocks at w_l, −w_{o+l}. Here ς = `Data.rowParameter`,
w = `Data.w`. -/
def gridParam j (τ : D.Φ) : HCParam (D.gridSigns z o i j) := fun x ↦
  let y := (D.gridBlockEquiv x).elim (Sum.elim (2 * D.rowParameter τ ·.1) fun (l, b) ↦ 2 * D.w
    (l + 1) τ + D.t - 1 - 2 * b) fun (l, b) ↦ D.t - 1 - 2 * (D.w (l + 1 + o) τ + z.toNat) - 2 * b
  bif z then y + 1 else ite ((j + i) % 2 = 1) (y - 1) y
```
