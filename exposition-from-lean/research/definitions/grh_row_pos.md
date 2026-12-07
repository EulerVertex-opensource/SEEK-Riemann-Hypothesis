---
type: definition
title: "Fixed numbering of rows at a place"
status: draft
depends_on: [grh_rank_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.rowPos"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "90-90"
  statement_hash: "c607feebbec8"
  proof_hash: "8bbe3e26aefe"
uses_definitions: []
---

## Statement

Let $`\Phi`$ be a set and let $`n`$ assign a finite set $`n_\tau`$ to each $`\tau\in\Phi`$. For each $`\tau\in\Phi`$, we write $`\mathrm{num}_\tau`$ for the fixed enumeration of the finite set $`n_\tau`$, chosen once and for all, which is a bijection

```math
\mathrm{num}_\tau\colon n_\tau\xrightarrow{\sim}\{0,\dots,|n_\tau|-1\}.
```

Here $`|n_\tau|`$ is the [number of elements](grh_rank_at.md) of $`n_\tau`$. The forward map assigns each row a position in $`\{0,\ldots,|n_\tau|-1\}`$, and the inverse map returns the row at that position. The two maps are mutual inverses. If $`n_\tau`$ is empty, the position set is empty as well.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L90-L90)

```lean
/-- The fixed numbering of the rows at the place τ: a chosen bijection from n_τ to {0, …, |n_τ|
− 1}. -/
abbrev PolyRep.rowPos := equivFin (n τ)
```
