---
type: lemma
title: "Gram relation is preserved under inversion"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "gram_inv_of_gram_eq"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "184-185"
---

## Statement

Let $`R`$ be a commutative ring with involution (`StarRing`), $`n`$ a finite index type, $`J, J' \in M_n(R)`$, and $`x \in \mathrm{GL}_n(R)`$. If $`x^* J x = J'`$, then
```math
(x^{-1})^* J' x^{-1} = J.
```

## Proof

Substituting $`J' = x^* J x`$ and applying the Gram multiplication identity (`gram_mul`) gives
```math
(x^{-1})^* (x^* J x) x^{-1} = (x x^{-1})^* J (x x^{-1}) = I_n^* J I_n = J.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L184-L185)

```lean
lemma gram_inv_of_gram_eq {J J'} {x : GL n R} (h : x.1ᴴ * J * x = J') : x⁻¹.1ᴴ * J' * x⁻¹ = J :=
  by simp [← h, ← gram_mul]
```
