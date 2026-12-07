---
type: lemma
title: "Entrywise criterion for a matrix to map to the identity"
status: draft
source:
  kind: note
depends_on: [grh_mem_int_gl]
uses_definitions: [grh_int_gl_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "intGL.map_eq_one"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "160-161"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings, $`O \subseteq R`$ a subring, $`n`$ a finite index type, $`f : O \to S`$ a ring homomorphism, and $`k \in \mathrm{intGL}(n, O)`$ an element of the [integral general linear subgroup](../definitions/grh_int_gl_2.md). Then the image of $`k`$ under the [reduction homomorphism](../definitions/grh_int_gl_map.md) $`\mathrm{intGL.map}(f) : \mathrm{intGL}(n, O) \to \mathrm{GL}_n(S)`$, obtained by applying $`f`$ to the matrix entries viewed in $`O`$, equals $`1`$ if and only if for all $`i, j \in n`$,
```math
f(k_{ij} - \delta_{ij}) = 0,
```
where $`k_{ij}`$ and $`\delta_{ij} = (1)_{ij}`$ are viewed as elements of $`O`$ via [the entrywise characterization](grh_mem_int_gl.md) of $`\mathrm{intGL}`$.

## Proof

Two elements of $`\mathrm{GL}_n(S)`$ are equal if and only if their underlying matrices agree entrywise. Since $`\mathrm{intGL.map}(f)(k)`$ has $`(i, j)`$-entry $`f(k_{ij})`$ and $`\mathrm{intGL.map}(f)(1) = 1`$ has $`(i, j)`$-entry $`f(\delta_{ij})`$, equality holds if and only if $`f(k_{ij}) - f(\delta_{ij}) = f(k_{ij} - \delta_{ij}) = 0`$ for all $`i, j`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L160-L161)

```lean
lemma intGL.map_eq_one : map f k = 1 ↔ ∀ i j, f (⟨_, (mem_intGL.1 k.2).1 i j⟩ - ⟨_, (mem_intGL.1
  (one_mem _)).1 i j⟩) = 0 := by simp [GeneralLinearGroup.ext_iff, ← (map f).map_one, -map_one]
```
