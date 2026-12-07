---
type: lemma
title: "The row order for $W_j$ is injective and puts positive signs first"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_pos_first_order, grh_signs_w, grh_order_w, grh_basis_number, grh_aux_pair, grh_data_k, grh_pos_rank, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.isPosFirstOrder_orderW"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "91-92"
  statement_hash: "6510612d0379"
  proof_hash: "35aa35480899"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ over $`P`$, let $`r`$ be the row rank, $`m`$ the number of theta lifts, and $`I_Y`$ the [row index set](../definitions/grh_row_index.md) of $`D`$. Fix a [lift index](../definitions/grh_lift_index.md) $`j\in\mathbb N`$ with $`1\le j\le m`$. Write $`\beta(x)`$ for the natural-number value of the [chosen numbering of the basis indices](../definitions/grh_basis_number.md) of $`Y_0`$ at $`x\in I_Y`$. Let $`p_j=k_D+j-1`$ be the [positive rank at index](../definitions/grh_pos_rank.md) $`j`$, where $`k_D`$ denotes the [column rank](../definitions/grh_data_k.md) of $`D`$. The bound $`j\ge 1`$ ensures that this subtraction in $`\mathbb N`$ does not truncate. The [sign function](../definitions/grh_signs_w.md) $`\varepsilon_j\colon I_Y\to\mathbb Z^\times`$ and the [signed order](../definitions/grh_order_w.md) $`o_j^{\mathrm{sgn}}\colon I_Y\to\mathbb Z`$ on the basis indices of the [signed diagonal space](../definitions/grh_space_w.md) $`W_j`$ are given by

```math
\varepsilon_j(x)=\begin{cases}
+1 & \beta(x)< p_j,\\
-1 & p_j\le \beta(x),
\end{cases}
\qquad
o_j^{\mathrm{sgn}}(x)=\begin{cases}
-1-\beta(x) & \varepsilon_j(x)=+1,\\
r-1-\beta(x) & \varepsilon_j(x)=-1.
\end{cases}
```

The expressions for $`o_j^{\mathrm{sgn}}`$ are evaluated in $`\mathbb Z`$. Then $`o_j^{\mathrm{sgn}}`$ is injective, and for every $`x,y\in I_Y`$, if $`\varepsilon_j(x)=+1`$ and $`\varepsilon_j(y)=-1`$, then $`o_j^{\mathrm{sgn}}(x)< o_j^{\mathrm{sgn}}(y)`$.

## Proof

The definition of $`\varepsilon_j`$ gives the two sign cases above. The [auxiliary pair](../definitions/grh_aux_pair.md) used in the signed order is the pair for $`D`$ at lift index $`j`$ and the trivial tame character. Its source coordinate numbering $`o_j`$ takes the natural-number value $`\beta(x)`$ at a positive row and $`r-1-\beta(x)`$, with natural-number subtraction, at a negative row. Since the chosen basis numbering $`\beta`$ is a bijection from $`I_Y`$ to $`\{n\in\mathbb N:0\le n< r\}`$, every row satisfies $`0\le \beta(x)< r`$. Hence $`r\ge 1`$ and $`\beta(x)\le r-1`$ whenever a row exists. When viewed in $`\mathbb Z`$, the two natural-number subtractions in the negative branch therefore agree with integer subtraction. The signed order takes $`-1`$ minus the integer value of $`o_j`$ at a positive row and the integer value of $`o_j`$ at a negative row. This gives the displayed formula for $`o_j^{\mathrm{sgn}}`$.

At a positive row $`x`$, we have $`o_j^{\mathrm{sgn}}(x)=-1-\beta(x)\le -1`$. At a negative row $`y`$, we have $`o_j^{\mathrm{sgn}}(y)=r-1-\beta(y)\ge 0`$. Thus $`o_j^{\mathrm{sgn}}(x)< o_j^{\mathrm{sgn}}(y)`$ for every such pair. Now suppose $`o_j^{\mathrm{sgn}}(x)=o_j^{\mathrm{sgn}}(y)`$. The two ranges just established force $`x`$ and $`y`$ to have the same sign. In either branch, cancellation gives $`\beta(x)=\beta(y)`$ as integers, hence also as natural numbers. The injectivity of the chosen basis numbering gives $`x=y`$. These are exactly the two conditions for a [positive-first order](../definitions/grh_is_pos_first_order.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L91-L92)

```lean
lemma isPosFirstOrder_orderW : IsPosFirstOrder (D.signsW j) (orderW j) := by grind [IsPosFirstOrder,
  Function.Injective, D.basisNumber.injective]
```
