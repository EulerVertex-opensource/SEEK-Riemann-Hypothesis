---
type: definition
title: "Diagonal matrix of signs"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "signMatrix"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "117-117"
---

## Statement

Let $`n`$ be an index type and $`s : n \to \mathbb{Z}^\times`$ a sign assignment. The *sign matrix* $`\mathrm{signMatrix}(s) \in M_n(\mathbb{C})`$ is the complex diagonal matrix
```math
\mathrm{signMatrix}(s) = \mathrm{diag}(s_i)_{i \in n},
```
whose $`(i, i)`$-entry is $`s_i \in \{\pm 1\} \subseteq \mathbb{C}`$ and whose off-diagonal entries are $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L117-L117)

```lean
def signMatrix (s : n → ℤˣ) := diagonal (s · : n → ℂ)
```
