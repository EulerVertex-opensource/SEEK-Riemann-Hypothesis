---
type: definition
title: "A chosen numbering of the basis indices of $Y_0$"
status: draft
depends_on: [grh_row_index, grh_bessel_index, grh_data_shape]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.basisNumber"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "281-281"
  statement_hash: "ead3e7ee2dab"
  proof_hash: "c48dd1e7b2fc"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$, and let $`r\in\mathbb N`$ be the row rank of $`D`$. The finite set $`I_Y=I_{\mathrm{Bessel}}`$ of [row indices](grh_row_index.md), the [Bessel basis index set](grh_bessel_index.md) of the [shape](grh_data_shape.md) of $`D`$, indexes the vectors $`e_1,\ldots,e_\varrho`$, the basis vectors of $`X_0`$, the middle vector $`z`$, and the vectors $`e_1^*,\ldots,e_\varrho^*`$. We write

```math
\beta : I_Y\xrightarrow{\ \sim\ }\{i\in\mathbb N\mid i< r\}
```

for a bijection chosen using the equality $`|I_Y|=r`$. The map $`\beta`$ assigns each basis index its zero-based label, and its inverse $`\beta^{-1}`$ assigns each label its basis index. The two inverse laws give $`\beta^{-1}(\beta(x))=x`$ for every $`x\in I_Y`$ and $`\beta(\beta^{-1}(i))=i`$ for every $`i\in\mathbb N`$ with $`i< r`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L281-L281)

```lean
/-- A chosen numbering of the basis indices of Y₀: a bijection from `Data.RowIndex` to {0, …, r −
1}. -/
def basisNumber := Fintype.equivFinOfCardEq D.card_rowIndex
```
