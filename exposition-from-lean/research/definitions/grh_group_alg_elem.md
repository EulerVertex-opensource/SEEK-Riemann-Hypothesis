---
type: definition
title: "Formal algebra element associated with a function on a finite type"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "groupAlgElem"
  module: "Lib.General.Combinatorics.Average"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Combinatorics/Average.lean"
  lines: "82-82"
---

## Statement

Let $`G`$ be a finite type and $`f : G \to \mathbb{C}`$ a function. In the free complex vector space on $`G`$, the vector $`\mathrm{groupAlgElem}(f)`$ is the formal sum
```math
\sum_{g \in G} f(g)e_g,
```
where $`e_g`$ is the basis vector indexed by $`g`$. Its coefficient at each $`g \in G`$ is $`f(g)`$. The construction uses only the finiteness of $`G`$ and applies even when $`G`$ has no multiplication.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Combinatorics/Average.lean#L82-L82)

```lean
@[simps] noncomputable def groupAlgElem : MonoidAlgebra ℂ G := ⟨Finsupp.equivFunOnFinite.symm f⟩
```
