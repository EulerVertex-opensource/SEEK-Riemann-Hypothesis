---
type: definition
title: "Fixed field of a subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_pro_galois]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "fixedFieldOf"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "29-30"
---

## Statement

Let $`\Omega / K`$ be a Galois extension with [profinite Galois group](../definitions/grh_is_pro_galois.md) $`\Gamma`$, and let $`H \le \Gamma`$ be a subgroup. The fixed field $`\Omega^H`$ is the intermediate field of $`\Omega / K`$ consisting of all elements of $`\Omega`$ fixed by every element of $`H`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L29-L30)

```lean
abbrev fixedFieldOf [IsProGalois Γ K Ω] (H : Subgroup Γ) : IntermediateField K Ω :=
  FixedPoints.intermediateField H
```
