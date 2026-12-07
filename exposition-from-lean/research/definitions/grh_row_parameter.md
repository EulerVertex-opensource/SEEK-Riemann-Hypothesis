---
type: definition
title: "Row parameter at an infinite place"
status: draft
depends_on: [grh_data_k, grh_data_h2, grh_data_w, grh_data_e, grh_data_phi, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.rowParameter"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "126-126"
  statement_hash: "5a7a22871c91"
  proof_hash: "20f30ef2b918"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`r,m\in\mathbb N`$ for the row rank and number of theta lifts of $`D`$. Let $`E`$ be the [CM field attached](grh_data_e.md) to $`D`$ and $`\Phi`$ its [set of infinite places](grh_data_phi.md). Put $`k=\max(r+1-m,0)`$ (see [the rank](grh_data_k.md) $`k`$) and $`h_2=r^8`$ (the [half-gap](grh_data_h2.md)).

For $`v\in\Phi`$ and $`j\in\mathbb N`$, let $`w_j(v)`$ denote the [natural-number weight](grh_data_w.md) of $`D`$ at $`v`$ with index $`j`$.

For each $`v\in\Phi`$ and every zero-based index $`i\in\mathbb N`$, we write $`l^{\mathrm{row}}_v(i)`$ for the row parameter, the integer
```math
l^{\mathrm{row}}_v(i)=
\begin{cases}
\lfloor k/2\rfloor-1-i, & i+1< k,\\
h_2-w_{\max(i+2-k,0)}(v), & i+1\ge k.
\end{cases}
```
The subtractions in the two branch values are in $`\mathbb Z`$. The weight index in the second branch uses truncated natural-number subtraction as in item 7 of the [total-function conventions](grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L126-L126)

```lean
/-- The entry i (from 0) of the row parameter at v: k/2 − 1 − i for i < k − 1, and
−w⁻_{i+2−k}(v) otherwise, where w⁻_j = `Data.w` j − h₂. -/
def rowParameter v i := ite (i + 1 < D.k) (D.k / 2 - 1 - i : ℤ) (D.h₂ - D.w (i + 2 - D.k) v)
```
