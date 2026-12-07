---
type: definition
title: "Conjugate holomorphic lowest K-type weight"
status: draft
depends_on: [grh_to_hc_param, grh_signs_w, grh_param_w, grh_basis_number, grh_data_2, grh_data_k, grh_lowest_k_type, grh_parameters_2, grh_pos_rank, grh_row_index, grh_row_parameter]
uses_definitions: [grh_param_w, grh_signs_w, grh_to_hc_param]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.conjHolWeight"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "47-47"
  statement_hash: "138a4a7836c0"
  proof_hash: "6a43fd57f9ba"
---

## Statement

Let $`P`$ be a [parameter datum](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$. Write $`m_D`$ for the number of theta lifts and $`r_D`$ for the row rank. Fix a natural number $`j`$ with $`1\le j\le m_D`$ and an infinite place $`\tau`$ of the [CM field](grh_data_e.md) $`E_D`$ attached to $`D`$. Let $`I=I_{Y_0}`$ be the finite [basis index set](grh_row_index.md) of $`Y_0`$. Write $`b_i=\beta_{D,\mathrm{row}}(i)\in\{0,\ldots,r_D-1\}`$ for the chosen [zero-based number](grh_basis_number.md) of $`i\in I`$ and $`l^{\mathrm{row}}(\tau,b_i)`$ for the [row parameter](grh_row_parameter.md) at that number.

Let $`l`$ be the negative of the [doubled row parameter](grh_param_w.md) at $`\tau`$, and let $`\varepsilon`$ be the [sign vector](grh_signs_w.md) of the [signed diagonal space](grh_space_w.md) $`W_j`$. Their entries are

```math
l_i=-2\,l^{\mathrm{row}}(\tau,b_i),\qquad
\varepsilon_i=\begin{cases}
-1 & \text{if }k_D^{\mathrm{col}}+j-1\le b_i,\\
+1 & \text{if } b_i< k_D^{\mathrm{col}}+j-1.
\end{cases}
```

The [column rank](grh_data_k.md) of $`D`$ is $`k_D^{\mathrm{col}}`$, and the [positive rank](grh_pos_rank.md) at stage $`j`$ is $`k_D^{\mathrm{col}}+j-1`$. This quantity is nonnegative because $`j\ge1`$.

For each $`i\in I`$, define the signed count over a subset $`S\subseteq I`$ by

```math
R_i(S)=\#\{a\in S:l_a< l_i\}-\#\{a\in S:l_i< l_a\}\in\mathbb Z.
```

Regard $`l`$ as a doubled Harish–Chandra parameter for $`\varepsilon`$ by the [identification with integer vectors](grh_to_hc_param.md). Its [lowest](grh_lowest_k_type.md) $`K`$-type is the conjugate holomorphic weight $`\Lambda^{\mathrm{conj}}(j,\tau)`$, the integer vector $`\Lambda\in\mathbb Z^I`$ regarded as a weight for the signs $`\varepsilon`$. Its entries are

```math
\Lambda_i=\left\lfloor\frac{l_i+R_i(I)}{2}\right\rfloor-R_i\bigl(\{a\in I:\varepsilon_a=\varepsilon_i\}\bigr),\qquad i\in I.
```

The two counts use strict comparisons, so entries tied with $`l_i`$ contribute zero. The division by $`2`$ rounds down, including for negative numerators. With $`\lambda=l/2`$, the formula is the coordinatewise floor of $`\lambda+\rho`$, followed by subtraction of $`2\rho_c`$, where $`\rho`$ and $`\rho_c`$ are the half sums of all roots and of compact roots, respectively, positive for $`l`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L47-L47)

```lean
/-- The weight Λ = λ + ρ − 2ρ_c (`HCParam.lowestKType`) for the signs of W_j, with λ = −ς at τ,
minus the row parameter. -/
noncomputable abbrev conjHolWeight τ := (toHCParam (D.signsW j) (-D.paramW τ)).lowestKType
```
