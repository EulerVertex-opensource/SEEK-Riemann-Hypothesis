---
type: lemma
title: "Cardinality of the basis index set at level zero"
status: draft
source:
  kind: note
depends_on: [grh_card_x]
uses_definitions: [grh_data_x, grh_data_k, grh_data_2, grh_data_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_X₀"
  module: "New.Filling.FillingData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingData.lean"
  lines: "42-42"
  statement_hash: "b98de3cf3324"
  proof_hash: "41457eefb73a"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`r`$ and $`m`$ for the corresponding parameters of $`D`$, and let $`k=\max\{r+1-m,0\}`$ be the [column rank](../definitions/grh_data_k.md), using natural-number subtraction truncated at zero. For $`j\in\mathbb N`$, let $`n_j=k+j(5r+1)`$ be the [rank](../definitions/grh_data_n.md) at stage $`j`$ and let $`I_{X_j}=\{0,\ldots,\max\{n_j-1,0\}-1\}\sqcup\{\ast\}`$ be the [basis index set](../definitions/grh_data_x.md) of $`X_j`$, where $`\{0,\ldots,a-1\}`$ is empty when $`a=0`$ and $`\sqcup`$ denotes disjoint union. Then $`|I_{X_0}|=k`$.

## Proof

[The cardinality of the basis index set](grh_card_x.md) gives $`|I_{X_j}|=n_j`$ for every natural index $`j`$ of the given data $`D`$. Taking $`j=0`$ gives $`|I_{X_0}|=n_0`$. By the definition of $`n_j`$, $`n_0=k+0\cdot(5r+1)=k`$, since multiplication by zero gives zero and adding zero leaves $`k`$ unchanged. Hence $`|I_{X_0}|=k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingData.lean#L42-L42)

```lean
lemma Data.card_X₀ : Fintype.card (D.X 0) = D.k := by grind [card_X, n]
```
