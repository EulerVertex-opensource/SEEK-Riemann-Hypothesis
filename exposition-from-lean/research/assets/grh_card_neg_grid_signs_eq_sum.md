---
type: lemma
title: "Counting Negative Signs at a Grid Node"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_grid_signs, grh_entry_sign, grh_data_k, grh_grid_block_equiv, grh_parameters_2, grh_data_2, grh_neg_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_neg_gridSigns_eq_sum"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "73-75"
  statement_hash: "da12e14f71bc"
  proof_hash: "411aba852a5a"
---

## Statement

Let $`j\in\mathbb N`$, let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. For every Boolean $`z`$ and every $`o,i\in\mathbb N`$, let $`\varepsilon`$ be $`0`$ for false and $`1`$ for true. Let $`r`$ be the natural number $`r`$ of $`D`$, $`m`$ its number of theta lifts, and $`k=\max\{r+1-m,0\}`$ its [rank](../definitions/grh_data_k.md) $`k`$. The number of indices at which the [sign function](../definitions/grh_grid_signs.md) $`\epsilon^{o}_{z,i,j}`$ takes the value $`-1`$ is
```math
\sum_{0\le n< r+\varepsilon}
\mathbf 1_{\{\mathrm{sgn}_{o,j}(\max\{n+1-k,0\})=-1\}}.
```
Here the sum is over natural numbers, the indicator takes values in $`\mathbb N`$, and the [entry sign](../definitions/grh_entry_sign.md) $`\mathrm{sgn}_{o,j}(a)=(-1)^{o+a+\min\{\max\{a-o,0\},j\}}`$ takes values in $`\mathbb Z^\times`$.

## Proof

The displayed formula for $`\mathrm{sgn}_{o,j}`$ follows directly from its defining equation when $`j>0`$. When $`j=0`$, the defining value at $`o=0`$ is $`(-1)^a`$, and each increment of $`o`$ multiplies the value by $`-1`$. Induction on $`o`$ gives $`(-1)^{o+a}`$, which is the displayed formula since the minimum with $`0`$ is zero.

Write $`t=5r`$ and $`\mathrm{Fin}(q)=\{n\in\mathbb N: n< q\}`$. The [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{z,i,j}`$ identifies the grid index set $`I_z(i,j)`$ with the disjoint union
```math
\bigl(\mathrm{Fin}(r+\varepsilon)\sqcup
(\mathrm{Fin}(i)\times\mathrm{Fin}(t+\varepsilon))\bigr)
\sqcup
(\mathrm{Fin}(j)\times\mathrm{Fin}(\max\{t-\varepsilon,0\})).
```
By definition, $`\#(\epsilon^{o}_{z,i,j})^{-1}(-1)`$ is the cardinality of the set of indices whose sign is $`-1`$. This cardinality equals the sum of the corresponding indicator over the finite grid index set, since each index contributes one exactly when it belongs to the set. Reindex this finite sum by the inverse of $`\beta_{z,i,j}`$, as in reindexing finite sums along a bijection.

By the definition of $`\epsilon^{o}_{z,i,j}`$, each index in either product summand has sign $`1`$. Its indicator is therefore zero, since $`1\ne -1`$ in $`\mathbb Z^\times`$. An index $`n`$ in the first summand has sign $`\mathrm{sgn}_{o,j}(\max\{n+1-k,0\})`$ by the same definition and the convention for natural-number subtraction. Thus the sum reduces to the indicators over $`\mathrm{Fin}(r+\varepsilon)`$. Enumerating this set by its natural-number values gives exactly the stated sum, with the empty sum equal to zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L73-L75)

```lean
lemma card_neg_gridSigns_eq_sum : negCount (D.gridSigns z o i j) = ∑ n ∈ range (D.r + z.toNat), ite
  (entrySign o j (n + 1 - D.k) = -1) 1 0 := by simp [negCount, ↓Fintype.card_subtype, ↓card_filter,
  reindex_equiv D.gridBlockEquiv.symm, gridSigns, sum_range, -sum_boole]; rfl
```
