---
type: definition
title: "Chosen bijection from the basis indices of $Y_m$ to the initial basis indices of $X_m$"
status: draft
depends_on: [grh_data_y, grh_init_index, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.lastIndexEquiv"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "54-54"
  statement_hash: "dd0b3d778a09"
  proof_hash: "a458d09fc02f"
uses_definitions: []
---

## Statement

For each parameter record $`P`$ and each admissible data record $`D\in\mathrm{Data}(P)`$, let $`m`$ and $`r`$ be the natural numbers of $`D`$, $`t=5r`$, $`k=\max(r+1-m,0)`$, and $`n_m=k+m(t+1)`$. Write $`\mathrm{Fin}(q)=\{i\in\mathbb N:i< q\}`$. The target is the set of [initial basis indices](grh_init_index.md) of $`X_m`$, namely $`\mathrm{Fin}(\max(n_m-1,0))`$, which is $`\{0,\ldots,n_m-2\}`$ when $`n_m\ge 2`$ and empty otherwise.

The source $`Y_m`$ is the $`m`$th [block index set](grh_data_y.md) in the recursion $`Y_0=I_Y`$ and $`Y_{j+1}=Y_j\sqcup\mathrm{Fin}(t)`$, where $`\sqcup`$ denotes tagged disjoint union. The set $`I_Y`$ of [row indices](grh_row_index.md) has an initial block of $`\varrho`$ indices, the basis indices of $`X_0`$, a singleton for the middle vector $`z`$, and a final block of $`\varrho`$ indices, where $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$.

Let $`h`$ be the equality $`|Y_m|=|\mathrm{Fin}(\max(n_m-1,0))|`$ established in the definition. We fix a bijection

```math
Y_m\simeq\{0,\ldots,n_m-2\}
```

chosen from the cardinality equality $`h`$, and use it to identify $`Y_m`$ with $`\{0,\ldots,n_m-2\}=\mathrm{Fin}(\max(n_m-1,0))`$. The bijection consists of a forward map $`Y_m\to\mathrm{Fin}(\max(n_m-1,0))`$, an inverse map $`\mathrm{Fin}(\max(n_m-1,0))\to Y_m`$, and the two identities asserting that their composites are the identity on their respective domains.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L54-L54)

```lean
/-- A chosen bijection between Y_m and the indices of X_m other than the last, which have the same
cardinality. -/
def lastIndexEquiv : D.Y D.m ≃ D.InitIndex D.m := equivOfCardEq (by simp; grind [ϱ])
```
