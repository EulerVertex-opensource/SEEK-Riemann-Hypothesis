---
type: lemma
title: "Cardinality of the disjoint union of row and auxiliary indices"
status: draft
source:
  kind: note
depends_on: [grh_card_row_index]
uses_definitions: [grh_row_index, grh_data_t]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_V"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "40-40"
  statement_hash: "60cd81e1a77b"
  proof_hash: "5a106e51ea3a"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`r`$ for the row rank and $`t=5r`$. Let $`I_Y`$ be the finite [row-index set](../definitions/grh_row_index.md) for the basis of the [chosen space](../definitions/grh_space_y.md) $`Y_0`$, and let $`I_t=\{i\in\mathbb N:i< t\}`$. Then
```math
\lvert I_Y\sqcup I_t\rvert=r+t.
```

## Proof

By [the cardinality of the row index set](grh_card_row_index.md), $`I_Y`$ has exactly $`r`$ elements. The set $`I_t`$ consists of the first $`t`$ natural numbers starting at zero and has exactly $`t`$ elements. For $`t=0`$, it is empty. The two canonical injections into the disjoint union are injective, their images are disjoint, and every element belongs to one of the two images. Counting the two images therefore gives
```math
\lvert I_Y\sqcup I_t\rvert=\lvert I_Y\rvert+\lvert I_t\rvert=r+t.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L40-L40)

```lean
lemma Data.card_V : Fintype.card (D.RowIndex ⊕ Fin D.t) = D.r + D.t := by simp [↓card_rowIndex]
```
