---
type: lemma
title: "A diagonal sign matrix squares to the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_sign_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "signMatrix_mul_self"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "126-126"
---

## Statement

Let $`n`$ be a finite index type and $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment. Then the [diagonal sign matrix](../definitions/grh_sign_matrix.md) $`\mathrm{signMatrix}(\varepsilon) \in M_n(\mathbb{C})`$ satisfies
```math
\mathrm{signMatrix}(\varepsilon) \cdot \mathrm{signMatrix}(\varepsilon) = I_n.
```

## Proof

The product of diagonal matrices is the diagonal matrix of entrywise products, and every unit $`\varepsilon_i \in \mathbb{Z}^\times = \{\pm 1\}`$ satisfies $`\varepsilon_i^2 = 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L126-L126)

```lean
lemma signMatrix_mul_self : signMatrix ε * signMatrix ε = 1 := by simp [signMatrix, ← Int.cast_mul]
```
