---
type: definition
title: "Saturation predicate for two units relative to a subring"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Sat"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "20-20"
  statement_hash: "c68de74f9cc8"
  proof_hash: "d3956b35a19e"
---

## Statement

Let $`B`$ be a ring, $`S`$ a subring of $`B`$, and $`g,u\in B^\times`$. We say that $`u`$ saturates $`g`$ relative to $`S`$ if $`u`$ and $`gu`$ belong to $`S`$ and there exist $`l,m\in S`$ such that
```math
u^{-1}=l+mg.
```
All products and the equality are taken in $`B`$, with the units identified with their underlying ring elements. The inverse is the inverse of $`u`$ in $`B^\times`$. The order of the factors in $`gu`$ and $`mg`$ is part of the definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L20-L20)

```lean
/-- For a subring S and units g, u of a ring: u and gu lie in S and lu + m·gu = 1 for some l, m
in S. For matrices this says uΛ = Λ ∩ g⁻¹Λ. -/
def Sat := ↑u ∈ S ∧ g.1 * u ∈ S ∧ ∃ l ∈ S, ∃ m ∈ S, u⁻¹ = l + m * g
```
