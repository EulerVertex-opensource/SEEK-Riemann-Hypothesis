---
type: lemma
title: "Compatibility of entrywise ring homomorphisms with conjugate-transpose congruence"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_conjTranspose_mul_mul"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "175-176"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings with involution (`StarRing`), $`n`$ a finite index type, and $`f : R \to S`$ a ring homomorphism commuting with the involutions ($`f(x^*) = f(x)^*`$ for all $`x \in R`$). For $`A \in M_n(R)`$, write $`A.{\mathrm{map}}(f) \in M_n(S)`$ for the matrix obtained by applying $`f`$ entrywise. Then for all matrices $`z, B \in M_n(R)`$,
```math
(z^* B z).{\mathrm{map}}(f) = (z.{\mathrm{map}}(f))^*\, B.{\mathrm{map}}(f)\, z.{\mathrm{map}}(f).
```

## Proof

Entrywise application of a ring homomorphism preserves matrix multiplication (`Matrix.map_mul`), and since $`f`$ commutes with the involution, it also commutes with conjugate transposition (`Matrix.conjTranspose_map`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L175-L176)

```lean
lemma map_conjTranspose_mul_mul (hf : ∀ x, f (star x) = star (f x)) (z B : Matrix n n R) :
    (zᴴ * B * z).map f = (z.map f)ᴴ * B.map f * z.map f := by simp [conjTranspose_map _ hf]
```
