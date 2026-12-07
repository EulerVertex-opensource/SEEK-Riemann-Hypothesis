---
type: definition
title: "Conjugation closure of a set of finite places of a CM field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Set.conjClosure"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "38-38"
---

## Statement

Let $`E`$ be a CM number field and let $`S`$ be a set of [finite places](../definitions/grh_fin_place.md) of $`E`$. The conjugation closure of $`S`$ is the union of $`S`$ with its preimage under complex conjugation on finite places:

```math
S.\mathrm{conjClosure} = S \cup \bar{S} = S \cup \{w : \bar{w} \in S\}.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L38-L38)

```lean
abbrev Set.conjClosure := S ∪ star ⁻¹' S
```
