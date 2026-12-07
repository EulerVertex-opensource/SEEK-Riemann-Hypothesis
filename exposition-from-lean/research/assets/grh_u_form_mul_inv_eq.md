---
type: lemma
title: "Form matrix intertwines an element of U(J) with its inverse"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.form_mul_inv_eq"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "203-203"
---

## Statement

Let $`R`$ be a commutative ring with involution (`StarRing`), $`n`$ a finite index type, and $`J \in M_n(R)`$. Define $`U(J)=\{h\in\mathrm{GL}_n(R)\mid h^*Jh=J\}`$, where $`h^*`$ denotes the conjugate transpose of $`h`$. For every $`g \in U(J)`$,
```math
J g^{-1} = g^* J.
```

## Proof

Since $`g \in U(J)`$, we have $`J = g^* J g`$. The inverse of $`g`$ exists because $`g \in \mathrm{GL}_n(R)`$. Multiplying on the right by $`g^{-1}`$ gives $`J g^{-1} = g^* J`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L203-L203)

```lean
lemma form_mul_inv_eq : J * g⁻¹ = g.1.1ᴴ * J := (mul_inv_eq_iff_eq_mul _).2 g.2.symm
```
