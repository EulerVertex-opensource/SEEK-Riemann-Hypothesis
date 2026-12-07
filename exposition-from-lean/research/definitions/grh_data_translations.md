---
type: definition
title: "Families of finite adelic translation matrices"
status: draft
depends_on: [grh_data_x, grh_data_e, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Translations"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "48-48"
  statement_hash: "402991da2b30"
  proof_hash: "3cf3ce646626"
uses_definitions: [grh_af]
---

## Statement

Fix parameters $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$. Let $`s`$ be the exponent of $`D`$, let $`E`$ be the [CM field](grh_data_e.md) of $`D`$ at $`s`$, and write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ with respect to its ring of integers $`\mathcal O_E`$. For each $`k\in\mathbb N`$, write $`n_k`$ for the rank of $`D`$ at stage $`k`$ and set $`X_k=\{0,1,\ldots,\max(n_k-1,0)-1\}\sqcup\{e_k\}`$, the [basis index set](grh_data_x.md) at stage $`k`$, where the first part is the set of natural numbers strictly less than $`\max(n_k-1,0)`$ and $`e_k`$ is a single extra index.

We write $`\mathrm{Translations}`$ for the set of all families $`x=(x_j)_{j\in\mathbb N}`$ with

```math
x_j\colon X_{j+1}\times X_j\longrightarrow\mathbb A_{E,f}.
```

For every $`j\ge 0`$, the value $`x_j(u,v)`$ is the entry in row $`u\in X_{j+1}`$ and column $`v\in X_j`$. All such families are allowed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L48-L48)

```lean
/-- Tuples (x_j) of finite adelic matrices with rows X_{j+1} and columns X_j, the translations
that define the data of a chain. -/
abbrev Data.Translations := ∀ j, D.X (j + 1) × D.X j → 𝔸f D.E
```
