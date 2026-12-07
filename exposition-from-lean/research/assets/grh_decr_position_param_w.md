---
type: lemma
title: "Decreasing position of the doubled row parameter"
status: draft
source:
  kind: note
depends_on: [grh_card_filter_basis_number, grh_param_w_lt_iff]
uses_definitions: [grh_param_w, grh_basis_number, grh_parameters_2, grh_data_2, grh_row_index, grh_row_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.decrPosition_paramW"
  module: "New.Filling.RowDimension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/RowDimension.lean"
  lines: "10-11"
  statement_hash: "041917cedebc"
  proof_hash: "5543fbd89f2a"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`r`$ for the row rank of $`D`$, let $`I_Y`$ be the finite set of [row indices](../definitions/grh_row_index.md), the basis index set of $`Y_0`$, and let $`\beta\colon I_Y\to\{0,\ldots,r-1\}`$ be the [chosen numbering of the basis indices](../definitions/grh_basis_number.md), with its values viewed as natural numbers. For every infinite place $`v`$ of the CM field $`E`$ of $`D`$ and every $`i\in I_Y`$, the [doubled row parameter](../definitions/grh_param_w.md) $`l_W(v,j)=2\,l^{\mathrm{row}}_v(\beta(j))\in\mathbb Z`$, where $`l^{\mathrm{row}}_v`$ is the [row parameter](../definitions/grh_row_parameter.md), satisfies
```math
\#\{j\in I_Y:l_W(v,i)< l_W(v,j)\}=\beta(i).
```

## Proof

Fix $`v`$ and $`i`$, and put $`b=\beta(i)`$. Since [the doubled row parameter reverses the order of the basis numbering](grh_param_w_lt_iff.md), for each $`j\in I_Y`$ we have
```math
l_W(v,i)< l_W(v,j)\quad\Longleftrightarrow\quad \beta(j)< b.
```
Since $`\beta(j)`$ is a natural number, the last inequality is equivalent to $`\beta(j)\in[0,b)\cap\mathbb N`$. Also, $`\beta(i)\in\{0,\ldots,r-1\}`$, so $`b< r`$ and hence $`b\le r`$. Apply the [count of row indices in a half-open interval of basis numbers](grh_card_filter_basis_number.md) with endpoints $`0`$ and $`b`$ and the condition $`l_W(v,i)< l_W(v,j)`$ on $`j`$. The interval equivalence and the bound $`b\le r`$ give cardinality $`b-0=b`$, with subtraction in $`\mathbb N`$. This includes $`b=0`$, when the interval is empty. By definition, this cardinality is the decreasing position $`\mathrm{pos}^{\downarrow}_{l_W(v,\cdot)}(i)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/RowDimension.lean#L10-L11)

```lean
lemma Data.decrPosition_paramW v i : decrPosition (D.paramW v) i = D.basisNumber i :=
  D.card_filter_basisNumber 0 _ (by simp [paramW_lt_iff]) (by simp)
```
