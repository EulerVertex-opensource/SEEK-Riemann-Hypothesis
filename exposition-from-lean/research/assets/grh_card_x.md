---
type: lemma
title: "Cardinality of the basis index set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_x, grh_data_n, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_X"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "64-64"
  statement_hash: "59449caa4e5c"
  proof_hash: "ac23e6c71eba"
---

## Statement

For every [parameter tuple](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, and every $`j\in\mathbb N`$, let $`m,r\in\mathbb N`$ be the corresponding entries of $`D`$. Set $`k=\max\{r+1-m,0\}`$, $`t=5r`$, and $`n_j=k+j(t+1)`$. The finite set $`X_j=\{i\in\mathbb N:i<\max\{n_j-1,0\}\}\sqcup\{\ast\}`$ has cardinality $`n_j`$. The maxima express truncated subtraction on natural numbers.

## Proof

Write $`L=\log x`$ for the stored logarithm of the scale $`x`$ of $`D`$, and let $`s`$ be its exponent. The power condition in the definition of admissible data gives an $`e\in\mathbb N`$ with $`s=22(e+1)`$, so $`s\ge 22`$. The inequality $`s\le 32L`$ yields $`L\ge 11/16`$. Thus $`9L/2\ge 99/32>1`$. For $`u\ge 0`$, the exponential series gives $`\exp(u)\ge 1+u`$, since all terms after the linear term are nonnegative. In particular, $`\exp(9L/2)\ge 2`$. The size intervals for $`m`$ and for $`r`$ in the definition of admissible data now give, with $`m`$ and $`r`$ viewed as real numbers,

```math
m\le 2\exp(L/2)\le \exp(9L/2)\exp(L/2)=\exp(5L)\le r.
```

The natural-number embedding into the reals preserves and reflects order, so $`m\le r`$ in $`\mathbb N`$. Hence $`k=r+1-m\ge 1`$, and $`n_j=k+j(t+1)\ge 1`$ for every $`j\in\mathbb N`$. The set $`\{i\in\mathbb N:i<\max\{n_j-1,0\}\}`$ therefore has exactly $`n_j-1`$ elements. The disjoint union adds one element, giving $`|X_j|=(n_j-1)+1=n_j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L64-L64)

```lean
lemma card_X : card (D.X j) = D.n j := by simp; grind
```
