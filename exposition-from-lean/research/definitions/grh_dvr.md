---
type: definition
title: "Discrete valuation ring"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DVR"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "25-25"
  statement_hash: "4290a39e9824"
  proof_hash: "4290a39e9824"
---

## Statement

Let $`O`$ be a commutative ring. We say that $`O`$ is a DVR if it satisfies two inherited conditions. The first asserts that $`O`$ is an integral domain. The second asserts that $`O`$ is a discrete valuation ring in the standard sense (a local principal ideal ring that is not a field). Thus

```math
O \text{ is a DVR} \iff O \text{ is an integral domain} \ \land\ O \text{ is a discrete valuation ring}.
```

Both conditions concern the given commutative ring structure on $`O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L25-L25)

```lean
/-- O is a discrete valuation ring (in particular a domain). -/
class DVR O [CommRing O] extends IsDomain O, IsDiscreteValuationRing O
```
