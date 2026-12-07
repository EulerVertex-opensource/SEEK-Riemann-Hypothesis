---
type: lemma
title: "The doubled row parameter reverses the order of the basis numbering"
status: draft
source:
  kind: note
depends_on: [grh_varsigma_strict_anti]
uses_definitions: [grh_param_w, grh_basis_number, grh_parameters_2, grh_data_2, grh_row_index, grh_row_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.paramW_lt_iff"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "49-50"
  statement_hash: "fb0e2919e57c"
  proof_hash: "33d37d6ee8a7"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, every infinite place $`\tau\in\Phi`$ of the field $`E`$ of $`D`$, and every pair of [row indices](../definitions/grh_row_index.md) $`a,b\in I_Y`$, let $`\beta`$ denote the [chosen basis numbering](../definitions/grh_basis_number.md), a bijection onto $`\{i\in\mathbb N:i< r\}`$, where $`r`$ is the row rank of $`D`$. Then
```math
l_W(\tau,a)< l_W(\tau,b)
\quad\Longleftrightarrow\quad \beta(b)<\beta(a),
```
where $`l_W`$ is the [doubled row parameter](../definitions/grh_param_w.md). The inequality on the left is in $`\mathbb Z`$, and the inequality on the right compares the underlying natural numbers.

## Proof

Write $`u`$ and $`v`$ for the underlying natural numbers of $`\beta(a)`$ and $`\beta(b)`$, respectively, and set $`f(i)=l^{\mathrm{row}}_\tau(i)`$ for $`i\in\mathbb N`$, the [row parameter](../definitions/grh_row_parameter.md). By the definition of $`l_W`$, the two parameter values are $`2f(u)`$ and $`2f(v)`$. Since multiplication by the positive integer $`2`$ preserves and reflects strict order in $`\mathbb Z`$, their strict comparison is equivalent to $`f(u)< f(v)`$.

The [strict decrease of the row parameter](grh_varsigma_strict_anti.md) gives strict antitonicity of $`f`$ on $`\mathbb N`$. Thus $`v< u`$ implies $`f(u)< f(v)`$. Conversely, if $`f(u)< f(v)`$, then $`u=v`$ would give equal values, and $`u< v`$ would give $`f(v)< f(u)`$ by strict antitonicity. Trichotomy therefore gives $`v< u`$, which is exactly $`\beta(b)<\beta(a)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L49-L50)

```lean
lemma Data.paramW_lt_iff τ {a b} : D.paramW τ a < D.paramW τ b ↔
  D.basisNumber b < D.basisNumber a := by simp [paramW, (varsigma_strictAnti ..).lt_iff_gt]
```
