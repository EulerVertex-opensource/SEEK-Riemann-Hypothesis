---
type: definition
title: "Conjugation isomorphism between unitary groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.conj"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "235-238"
---

## Statement

Let $`R`$ be a commutative ring with involution (`StarRing`) and $`n`$ a finite index type. For every $`A \in M_n(R)`$, define the unitary subgroup $`U(A)`$ by the [membership condition](../assets/grh_mem_u.md)
```math
U(A) = \{g \in \mathrm{GL}_n(R) \mid g^* A g = A\},
```
where $`*`$ denotes conjugate transpose.

Let $`J, J' \in M_n(R)`$ and $`x \in \mathrm{GL}_n(R)`$ with $`h : x^* J x = J'`$. The *conjugation isomorphism*
```math
U.\mathrm{conj}(x, h) : U(J') \xrightarrow{\;\sim\;} U(J)
```
is the group isomorphism sending $`g \in U(J')`$ to $`x g x^{-1} \in U(J)`$, with inverse $`g \mapsto x^{-1} g x`$ (well-defined by [the Gram multiplication identity](../assets/grh_gram_mul_of_gram_eq.md) and [the Gram inversion identity](../assets/grh_gram_inv_of_gram_eq.md)).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L235-L238)

```lean
@[simps! apply_coe symm_apply_coe] def conj (x : GL n R) {J J'} (h : x.1ᴴ * J * x = J') :
  U J' ≃* U J := by use! fun g ↦ ⟨_, gram_mul_of_gram_eq (gram_mul_of_gram_eq h g.2)
  (gram_inv_of_gram_eq h)⟩, fun g ↦ ⟨_, gram_mul_of_gram_eq
  (gram_mul_of_gram_eq (gram_inv_of_gram_eq h) g.2) h⟩ <;> intro <;> simp [mul_assoc]
```
