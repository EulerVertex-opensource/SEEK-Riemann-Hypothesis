---
type: definition
title: "Lift rank condition for a pair"
status: draft
depends_on: [grh_data_pair]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Pair.HasLiftRank"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "227-227"
  statement_hash: "ad7ae631f798"
  proof_hash: "50a110ff7d24"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, let $`p\in\mathrm{Pair}`$ be a [pair](grh_data_pair.md) for $`D`$, and let $`n`$ be a finite index set. Write $`z\in\mathbb N`$ for the natural-number component of $`p`$. We say that $`p`$ has lift rank $`n`$ if

```math
|n|=2z\ \land\ 2\le z.
```

Here $`|n|`$ counts the elements of the index set. Both the cardinality equality and the lower bound are in $`\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L227-L227)

```lean
/-- The index set n has 2z elements and z ≥ 2, for the pair p = (ν, z). -/
abbrev HasLiftRank {D} (p : @Pair P D) n [Fintype.{0} n] := Fintype.card n = 2 * p.z ∧ 2 ≤ p.z
```
