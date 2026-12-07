---
type: lemma
title: "The coordinate projection matrix is a star projection"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_coord_proj]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isStarProjection_coordProj"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "79-80"
---

## Statement

Let $`n`$ be a finite index set and let $`p : n \to \mathrm{Prop}`$ be a decidable predicate. Then the [coordinate projection matrix](../definitions/grh_coord_proj.md) $`P = \mathrm{coordProj}(p) \in M_n(\mathbb{C})`$ is a star projection, that is, $`P^2 = P`$ and $`P^* = P`$.

## Proof

Since $`P`$ is a diagonal matrix with entries in $`\{0, 1\} \subset \mathbb{R}`$, both $`P^2 = P`$ and $`P^* = P`$ hold directly entrywise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L79-L80)

```lean
lemma isStarProjection_coordProj :
  IsStarProjection (coordProj p) := by aesop (add simp [isStarProjection_iff', coordProj, star])
```
