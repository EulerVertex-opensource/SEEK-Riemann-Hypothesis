---
type: definition
title: "Residue ring of a modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Modulus.ResRing"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "33-33"
---

## Statement

Let $`E`$ be a CM number field and let $`\mathfrak{m}`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$. The residue ring $`\mathfrak{m}.\mathrm{ResRing}`$ of $`\mathfrak{m}`$ is the quotient ring

```math
\mathfrak{m}.\mathrm{ResRing} = \mathcal{O}_E / \mathfrak{m}.\mathrm{ideal},
```

where $`\mathfrak{m}.\mathrm{ideal}`$ is the ideal underlying the modulus $`\mathfrak{m}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L33-L33)

```lean
abbrev ResRing (𝔪 : Modulus E) := _ ⧸ 𝔪.ideal
```
