---
type: definition
title: "Block-diagonal part of a complex matrix determined by signs"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_entry_mask]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "blockDiagPart"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "68-68"
---

## Statement

Let $`n`$ be a finite index type and $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment. The *block-diagonal part* map $`\mathrm{blockDiagPart}(\varepsilon) : M_n(\mathbb{C}) \to M_n(\mathbb{C})`$ is the continuous $`\mathbb{C}`$-linear map obtained as the [entry mask](../definitions/grh_entry_mask.md) for the relation $`\varepsilon_i = \varepsilon_j`$: for a matrix $`g \in M_n(\mathbb{C})`$, its $`(i,j)`$-entry is $`g_{ij}`$ if $`\varepsilon_i = \varepsilon_j`$ and $`0`$ otherwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L68-L68)

```lean
def blockDiagPart (ε : n → ℤˣ) := entryMask (ε · = ε ·)
```
