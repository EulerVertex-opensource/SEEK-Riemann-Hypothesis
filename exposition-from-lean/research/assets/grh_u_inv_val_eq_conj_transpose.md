---
type: lemma
title: "The inverse of a unitary matrix is its conjugate transpose"
status: draft
source:
  kind: note
depends_on: [grh_u_form_mul_inv_eq]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.inv_val_eq_conjTranspose"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "209-210"
---

## Statement

Let $`R`$ be a commutative ring with involution (`StarRing`), $`n`$ a finite index type, and $`g \in U(I_n)`$ an element of the unitary group of the identity matrix. Then the underlying matrix of $`g^{-1}`$ equals the conjugate transpose $`g^*`$:
```math
g^{-1} = g^*.
```

## Proof

Applying the [intertwining identity](grh_u_form_mul_inv_eq.md) for $`U(J)`$ with $`J = I_n`$ gives $`I_n g^{-1} = g^* I_n`$, hence $`g^{-1} = g^*`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L209-L210)

```lean
lemma inv_val_eq_conjTranspose (g : U (1 : Matrix n n R)) : g⁻¹.1.1 =
  gᴴ := by grind [form_mul_inv_eq]
```
