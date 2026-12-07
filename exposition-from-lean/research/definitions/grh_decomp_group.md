---
type: definition
title: "Decomposition group of a valuation subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "decompGroup"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "50-50"
---

## Statement

Let $`\Gamma`$ be a group acting by ring automorphisms on a field $`\Omega`$, and let $`A`$ be a valuation subring of $`\Omega`$. The decomposition group $`D(A)`$ is the stabilizer of $`A`$ in $`\Gamma`$, consisting of all $`\sigma \in \Gamma`$ with $`\sigma(A) = A`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L50-L50)

```lean
abbrev decompGroup := stabilizer Γ A
```
