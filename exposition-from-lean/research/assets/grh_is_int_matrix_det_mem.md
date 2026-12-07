---
type: lemma
title: "The determinant of a matrix with entries in a subring lies in that subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_int_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsIntMatrix.det_mem"
  module: "Lib.General.Algebra.GeneralisedIndex"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/GeneralisedIndex.lean"
  lines: "10-11"
---

## Statement

Let $`A`$ be a commutative ring, $`R \subseteq A`$ a subring, $`n`$ a finite index type, and $`M \in M_n(A)`$ a matrix whose [entries all lie](../definitions/grh_is_int_matrix.md) in $`R`$. Then $`\det(M) \in R`$.

## Proof

Viewing $`M`$ as a matrix $`M_0 \in M_n(R)`$ via the subring inclusion $`R \hookrightarrow A`$, compatibility of the determinant with ring homomorphisms (`RingHom.map_det`) yields $`\det(M) = \det(M_0) \in R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/GeneralisedIndex.lean#L10-L11)

```lean
lemma IsIntMatrix.det_mem (h : IsIntMatrix R M) : M.det ∈ R :=
  R.subtype.map_det (⟨_, h · ·⟩) ▸ by simp
```
