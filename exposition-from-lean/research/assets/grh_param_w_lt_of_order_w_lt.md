---
type: lemma
title: "The doubled row parameter is strictly increasing in the order on rows of equal sign"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_signs_w, grh_order_w, grh_param_w, grh_basis_number, grh_data_2, grh_parameters_2, grh_row_index, grh_row_parameter]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.paramW_lt_of_orderW_lt"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "94-95"
  statement_hash: "ba5b6c236076"
  proof_hash: "2b9ae6806132"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$. Let $`m_D`$ be the number of theta lifts of $`D`$ and $`E_D`$ its [CM field](../definitions/grh_data_e.md). Let $`j\in\{1,\ldots,m_D\}`$ be a [lift index](../definitions/grh_lift_index.md), let $`\tau`$ be an infinite place of $`E_D`$, and let $`a,b\in I_{Y_0}`$ be [row indices](../definitions/grh_row_index.md). Write $`s_j(c)=\varepsilon_j(c)\in\mathbb Z^\times`$ for the [sign of row](../definitions/grh_signs_w.md) $`c`$ and $`O_j(c)\in\mathbb Z`$ for its [signed order](../definitions/grh_order_w.md) at lift index $`j`$ in the untwisted auxiliary pair. Let
```math
p_\tau(c)=l_W(\tau,c)=2l^{\mathrm{row}}_\tau\bigl(\beta_{D,\mathrm{row}}(c)\bigr)\in\mathbb Z
```
be the [doubled row parameter](../definitions/grh_param_w.md), where $`l^{\mathrm{row}}_\tau`$ is the [row parameter](../definitions/grh_row_parameter.md) and $`\beta_{D,\mathrm{row}}`$ is the [chosen basis numbering](../definitions/grh_basis_number.md). If $`s_j(a)=s_j(b)`$ and $`O_j(a)< O_j(b)`$, then $`p_\tau(a)< p_\tau(b)`$.

## Proof

Put $`r=r_D`$, the row rank of $`D`$, and write $`\nu(c)=\beta_{D,\mathrm{row}}(c)`$, viewed as a natural number in $`\{0,\ldots,r-1\}`$. For the [auxiliary pair](../definitions/grh_aux_pair.md) $`O`$ at the trivial twist and lift index $`j`$, the natural-number source label is $`\mathrm{ord}_{O,\mathrm{src}}(c)=\nu(c)`$ when $`s_j(c)=1`$ and $`\mathrm{ord}_{O,\mathrm{src}}(c)=r-1-\nu(c)`$ otherwise. In the latter formula, $`\nu(c)< r`$ gives $`\nu(c)+1\le r`$, so both natural-number subtractions agree with the corresponding integer subtractions.

By the definition of the [signed order](../definitions/grh_order_w.md), $`O_j(c)`$ is $`-1-\mathrm{ord}_{O,\mathrm{src}}(c)`$ when $`s_j(c)=1`$ and $`\mathrm{ord}_{O,\mathrm{src}}(c)`$ otherwise, with both values taken in $`\mathbb Z`$. Since $`a`$ and $`b`$ have equal signs, they use the same branch. If their common sign is $`1`$, the hypothesis $`O_j(a)< O_j(b)`$ reads $`-1-\nu(a)<-1-\nu(b)`$. Otherwise it reads $`r-1-\nu(a)< r-1-\nu(b)`$. In either case, canceling the common integer constant and reversing the inequality under negation gives $`\nu(b)<\nu(a)`$. The [equivalence between strict comparison of the doubled row parameters and reverse strict comparison of the basis numbers](grh_param_w_lt_iff.md) now yields $`p_\tau(a)< p_\tau(b)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L94-L95)

```lean
lemma paramW_lt_of_orderW_lt τ a b : D.signsW j a = D.signsW j b → orderW j a < orderW j b →
  D.paramW τ a < D.paramW τ b := by simp; grind
```
