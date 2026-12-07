---
type: definition
title: "Basis index with numbering capped at the last index"
status: draft
depends_on: [grh_basis_number, grh_parameters_2, grh_data_2, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.basisVec"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "49-49"
  statement_hash: "76ea8954af08"
  proof_hash: "ef1d892fa708"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter datum](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$. Write $`r`$ for the natural number $`r`$ of $`D`$, let $`I_Y`$ be the set of [row indices](grh_row_index.md), the basis index set of $`Y_0`$, and let $`\beta\colon I_Y\to\{0,\ldots,r-1\}`$ be the [chosen numbering bijection](grh_basis_number.md). We write $`e_D\colon\mathbb N\to I_Y`$ for the map

```math
e_D(i)=\beta^{-1}\bigl(\min\{i,r-1\}\bigr).
```

The argument of $`\beta^{-1}`$ is the element of $`\{0,\ldots,r-1\}`$ with natural-number value $`\min\{i,r-1\}`$. Admissibility gives $`r=3^{e+1}`$ for some $`e\in\mathbb N`$, so $`r>0`$. Thus the natural-number subtraction $`r-1`$ agrees with ordinary subtraction, and $`\min\{i,r-1\}\le r-1< r`$. In particular, every $`i\ge r`$ gives the basis index numbered $`r-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L49-L49)

```lean
/-- For a natural number i, the basis index of Y₀ whose number under `Data.basisNumber` is min(i, r
− 1). -/
def basisVec i := D.basisNumber.symm ⟨i ⊓ (D.r - 1), by grind⟩
```
