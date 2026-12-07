---
type: definition
title: "Basis index set $I_{X_j}$ of $X_j$"
status: draft
depends_on: [grh_init_index, grh_parameters_2, grh_data_2, grh_data_n, grh_data_k, grh_data_t]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.X"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "259-259"
  statement_hash: "633cb29f266b"
  proof_hash: "ec47c6a5fc35"
uses_definitions: []
---

## Statement

Fix [admissible parameters](grh_parameters_2.md) $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, and $`j\in\mathbb N`$. Let $`n_j=k+j(t+1)`$ be the [rank](grh_data_n.md) at stage $`j`$, where $`k`$ is the [column rank](grh_data_k.md) and $`t`$ is the [parameter](grh_data_t.md) $`t`$ of $`D`$. The [initial basis indices](grh_init_index.md) form the set $`\mathrm{Fin}(n_j-1)=\{0,\dots,n_j-2\}`$ with $`n_j-1`$ elements, using truncated natural-number subtraction. It indexes the basis vectors of $`X_j`$ other than the last. We write $`I_{X_j}`$ for the basis index set
```math
I_{X_j}=\mathrm{Fin}(n_j-1)\sqcup\{*\},
```
the disjoint union of $`\mathrm{Fin}(n_j-1)`$ with a one-point set. The point $`*`$ is the extra index for the last basis vector $`e`$. The cardinality of $`I_{X_j}`$ is $`(n_j-1)+1`$, with truncated subtraction. This equals $`n_j`$ when $`n_j\ge 1`$ and equals $`1`$ when $`n_j=0`$. The definition depends on $`D`$ only through $`n_j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L259-L259)

```lean
/-- The basis index set of X_j: n_j − 1 indices together with one extra point for the last basis
vector e. -/
abbrev X := D.InitIndex j ⊕ Unit
```
