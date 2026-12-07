---
type: definition
title: "Determinant exponent of an auxiliary pair"
status: draft
depends_on: [grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "AuxPair.detExp"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "88-88"
  statement_hash: "074152e072e7"
  proof_hash: "516edad1e24d"
uses_definitions: [grh_cm_type_2]
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](grh_cm_type_2.md), given by a choice of complex embedding inducing each infinite place, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`E`$, $`r`$, $`n`$, with column multiplicities $`k^-_O`$. For each infinite place $`\tau\in V_E^\infty`$, we write $`e_O(\tau)`$ for the determinant exponent of $`O`$ at $`\tau`$, the integer obtained by negating the sum of the natural numbers $`k^-_O(\tau,i)`$ over $`1\le i<|n|`$:
```math
e_O(\tau)
:=-\left(\sum_{\substack{i\in\mathbb N\\1\le i<|n|}} k^-_O(\tau,i)\right)\in\mathbb Z.
```
Here $`|n|`$ is the cardinality of $`n`$, the sum is taken in $`\mathbb N`$ and then embedded into $`\mathbb Z`$ before negation, and an empty sum is zero. The auxiliary-pair data include $`|r|<|n|`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L88-L88)

```lean
abbrev detExp τ := -((∑ i ∈ .Ico 1 (card n), O.colsMinus τ i :) : ℤ)
```
