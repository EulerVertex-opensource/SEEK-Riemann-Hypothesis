---
type: definition
title: "Completion of a number field at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "LocField"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "54-54"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. The local field $`E_w`$ (`LocField w`) is the $`w`$-adic completion of $`E`$ with respect to the valuation determined by the nonzero prime ideal $`w`$ of $`\mathcal{O}_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L54-L54)

```lean
abbrev LocField := w.adicCompletion E
```
