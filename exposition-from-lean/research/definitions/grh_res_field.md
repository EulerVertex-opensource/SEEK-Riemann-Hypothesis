---
type: definition
title: "Residue field at a finite place of a number field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_loc_int_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "ResField"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "64-64"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. The residue field $`k_w`$ (`ResField w`) is the residue field of the [local ring of integers](../definitions/grh_loc_int_2.md) $`\mathcal{O}_{E,w}`$ of the completion $`E_w`$, equipped with its canonical field structure and $`\mathcal{O}_E`$-algebra structure.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L64-L64)

```lean
@[instance_reducible] def ResField := ResidueField (LocInt w) deriving Field, Algebra (𝓞 E)
```
