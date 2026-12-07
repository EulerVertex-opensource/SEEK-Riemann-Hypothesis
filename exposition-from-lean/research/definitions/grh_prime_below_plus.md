---
type: definition
title: "Contraction of a finite place to the maximal real subfield"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_unram_cm_field, grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "primeBelowPlus"
  module: "New.Selmer.ReciprocityLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ReciprocityLaw.lean"
  lines: "27-27"
---

## Statement

Let $`E`$ be a [CM number field equipped with an embedding](../definitions/grh_unram_cm_field.md) into $`\Omega`$ and containing a primitive $`5040`$-th root of unity. Write $`E^+`$ for its maximal real subfield. For every [finite place](../definitions/grh_fin_place.md) $`w`$ of $`E`$, $`\mathrm{primeBelowPlus}(w)`$ is the finite place of $`E^+`$ obtained by contracting the nonzero prime ideal corresponding to $`w`$ along the inclusion $`\mathcal O_{E^+}\hookrightarrow\mathcal O_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ReciprocityLaw.lean#L27-L27)

```lean
noncomputable abbrev primeBelowPlus := w.below (maximalRealSubfield E)
```
