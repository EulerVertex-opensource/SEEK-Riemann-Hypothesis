---
type: definition
title: "The unit group of a field in additive notation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteUnits"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "31-31"
  statement_hash: "8a521872e641"
  proof_hash: "ee899fc13861"
---

## Statement

Let $`\Omega`$ be a field. We write $`\Omega^\times`$ for the unit group of $`\Omega`$ written additively. Its elements are the nonzero elements of $`\Omega`$. The additive zero is $`1_\Omega`$, addition is multiplication in $`\Omega^\times`$, and additive negation is multiplicative inversion. The documented convention is to use the discrete topology, in which every subset is open. The definition itself only introduces the unit group in additive notation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L31-L31)

```lean
/-- The multiplicative group Ω^×, written additively; it is given the discrete topology. -/
abbrev DiscreteUnits := Additive Ωˣ
```
