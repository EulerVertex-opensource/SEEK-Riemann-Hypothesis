---
type: definition
title: "Root discriminant of the number field attached to admissible data"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_e]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.rootDisc"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "78-78"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$, the root discriminant of the [CM number field](../definitions/grh_data_e.md) $`E`$ attached to $`D`$ is $`\mathrm{rd}(E)=|\mathrm{disc}(E)|^{1/[E:\mathbb Q]}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L78-L78)

```lean
abbrev rootDisc := rootDiscr D.E
```
