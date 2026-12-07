---
type: definition
title: "Sign function on (infinite place, coordinate) pairs"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realSigns"
  module: "Lib.Weil.MixedModel.AdelicSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/AdelicSum.lean"
  lines: "250-250"
  statement_hash: "8102bfd98cb0"
  proof_hash: "6166f60afae5"
---

## Statement

Let $`E`$ be a field and $`n`$ a set, with no further structure assumed. Let $`s\colon n\to\mathbb Z^\times`$ assign a unit of the integers ($`+1`$ or $`-1`$) to each coordinate. We write $`s_\infty\colon V_E^\infty\times n\to\mathbb Z^\times`$ for the function $`(v,i)\mapsto s_i`$ on pairs of an infinite place $`v`$ of $`E`$ and a coordinate $`i`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. It returns the sign of the coordinate $`i`$ and ignores the infinite place $`v`$. Equivalently, $`s_\infty=s\circ\mathrm{pr}_2`$, where $`\mathrm{pr}_2`$ is the projection onto the second factor.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/AdelicSum.lean#L250-L250)

```lean
/-- The sign function on pairs (infinite place, coordinate) that returns the sign of the
coordinate, ignoring the place. -/
abbrev realSigns : InfinitePlace E × n → ℤˣ := fun p ↦ s p.2
```
