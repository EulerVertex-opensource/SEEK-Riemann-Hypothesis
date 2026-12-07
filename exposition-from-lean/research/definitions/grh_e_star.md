---
type: definition
title: "Index of the basis vector e*_a in the last block of the split index set"
status: draft
depends_on: [grh_split_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eStar"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "80-80"
  statement_hash: "0f17ecb11e3b"
  proof_hash: "0e8b8f56a040"
---

## Statement

Let $`\varrho`$ be a natural number and $`\mu`$ a set, and write $`\mathrm{Fin}\varrho=\{0,\dots,\varrho-1\}`$. The [split index set](grh_split_index.md) $`\mathrm{Fin}\varrho\oplus\mu\oplus\mathrm{Fin}\varrho`$ is the disjoint union of three blocks: a first block indexed by $`\mathrm{Fin}\varrho`$, a middle block indexed by $`\mu`$, and a last block indexed by $`\mathrm{Fin}\varrho`$. The sum is right-nested, so it is $`\mathrm{Fin}\varrho\oplus(\mu\oplus\mathrm{Fin}\varrho)`$. For $`a\in\mathrm{Fin}\varrho`$, we write $`e_a^*\in\mathrm{Fin}\varrho\oplus\mu\oplus\mathrm{Fin}\varrho`$ for the element $`a`$ of the last block $`\mathrm{Fin}\varrho`$. It is the index of the basis vector $`e_a^*`$; the basis vectors themselves are not defined here.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L80-L80)

```lean
/-- The index of the basis vector e*_a, in the last of the three blocks. -/
@[match_pattern] abbrev eStar {ϱ} (a : Fin ϱ) : SplitIndex ϱ μ := .inr (.inr a)
```
