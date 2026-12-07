---
type: lemma
title: "Membership in the unitary subgroup of a matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_U"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "197-197"
---

## Statement

Let $`R`$ be a commutative ring with involution (`StarRing`), $`n`$ a finite index type, $`J \in M_n(R)`$, and $`g \in \mathrm{GL}_n(R)`$. Then $`g`$ belongs to the unitary subgroup $`U(J) \subseteq \mathrm{GL}_n(R)`$ if and only if
```math
g^* J g = J.
```

## Proof

Immediate by definition of the subgroup $`U(J)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L197-L197)

```lean
lemma mem_U {g} : g ∈ U J ↔ g.1ᴴ * J * g = J := .rfl
```
