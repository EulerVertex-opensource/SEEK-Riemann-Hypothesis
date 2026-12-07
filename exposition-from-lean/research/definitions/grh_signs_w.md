---
type: definition
title: "Signs on the basis indices of W_j"
status: draft
depends_on: [grh_pos_rank, grh_basis_number, grh_row_index, grh_data_k]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.signsW"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "295-295"
  statement_hash: "75e74e16f90b"
  proof_hash: "6960d1f63b12"
uses_definitions: []
---

## Statement

For parameters $`P`$, admissible data $`D`$ for $`P`$, and each $`j\in\mathbb N`$, we write $`\varepsilon_j\colon I_Y\to\mathbb Z^\times`$ for the function that assigns a sign to each element of the set $`I_Y`$ of [row indices](grh_row_index.md), according to the chosen numbering of the basis indices of $`Y_0`$.

Let $`r`$ and $`m`$ be the corresponding entries of $`D`$, and let $`\beta\colon I_Y\xrightarrow{\sim}\{0,\ldots,r-1\}`$ be the [chosen numbering of the basis indices](grh_basis_number.md) of $`Y_0`$, obtained from an enumeration of the finite set $`I_Y`$ using [the cardinality of the row index set](../assets/grh_card_row_index.md). Writing $`\beta(i)`$ for its natural-number value in $`\{0,\ldots,r-1\}`$, set
```math
k=\max(r+1-m,0).
```
Then, for every $`i\in I_Y`$,
```math
\varepsilon_j(i)=
\begin{cases}
-1,&\max\{k+j-1,0\}\le \beta(i),\\
+1,&\max\{k+j-1,0\}>\beta(i).
\end{cases}
```
Here $`\mathbb Z^\times`$ is the group of units of the integers, and both signs are elements of that group. The maxima express truncated natural-number subtraction in [the rank](grh_data_k.md) $`k`$ and in the [positive rank](grh_pos_rank.md) $`\max\{k+j-1,0\}`$ at index $`j`$; the definition applies to every $`j\in\mathbb N`$, including $`j=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L295-L295)

```lean
def signsW i := ite (D.posRank j ≤ D.basisNumber i) (-1 : ℤˣ) 1
```
