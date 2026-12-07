---
type: definition
title: "Product of General Linear Groups at the Chosen Finite Places"
status: draft
depends_on: [grh_level_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.ChosenGL"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "33-35"
  statement_hash: "6ceeac53c118"
  proof_hash: "a6f99bdee8bc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field and let $`\mathsf P`$ be [level-place data](grh_level_places.md) for $`E`$. It consists of finite index sets $`I`$ and $`J`$, a map $`i\mapsto w^{\mathrm{ch}}_i`$ from $`I`$ to the set $`\Sigma_f(E)`$ of finite places of $`E`$ assigning the chosen places, and a map $`j\mapsto w^{\mathrm{tw}}_j`$ from $`J`$ to $`\Sigma_f(E)`$ assigning the twist places. Here $`\Sigma_f(E)`$ is the set of nonzero prime ideals of the ring of integers of $`E`$. The combined map on $`I\sqcup J`$ is injective, and for every pair of indices in $`I\sqcup J`$, the conjugate of the place assigned to the first differs from the place assigned to the second. This condition includes pairs with equal indices.

For any finite index set $`r`$, we write $`\mathcal G^{\mathrm{ch}}_{\mathsf P,r}`$ for the product of general linear groups at the chosen places:

```math
\mathcal G^{\mathrm{ch}}_{\mathsf P,r}=\prod_{i\in I}\mathrm{GL}_{r}\bigl(k_{w^{\mathrm{ch}}_i}\bigr).
```

Here $`k_{w^{\mathrm{ch}}_i}`$ is the residue field of the ring of integers of the completion $`E_{w^{\mathrm{ch}}_i}`$, obtained by quotienting that local ring by its maximal ideal. The group $`\mathrm{GL}_{r}(k)`$ consists of invertible matrices over $`k`$ whose rows and columns are both indexed by $`r`$. An element of $`\mathcal G^{\mathrm{ch}}_{\mathsf P,r}`$ assigns one such matrix to each chosen index $`i`$, with multiplication and inversion performed componentwise and the identity given by the family of identity matrices. An empty chosen index set gives the trivial group. An empty matrix index set also gives the trivial group, since each factor then consists of the unique empty matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L33-L35)

```lean
/-- The finite group given by the product over the M-places w of GL_r of the residue field at w. -/
abbrev LevelPlaces.ChosenGL (r : Type) [Fintype r] := ∀ i, GL r (ResField (S.chosenPlace i))
```
