---
type: lemma
title: "Lifting a unitary element with a prescribed matrix"
status: draft
source:
  kind: note
depends_on: [grh_map_conj_transpose_mul_mul, grh_mem_u]
uses_definitions: [grh_u_of, grh_u_map]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.mem_range_map"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "230-232"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings with involution (`StarRing`), $`n`$ a finite index type, and $`f : R \to S`$ an injective ring homomorphism commuting with the involutions. Write $`A.\mathrm{map}(f)`$ for the matrix obtained by applying $`f`$ entrywise to $`A \in M_n(R)`$. Let $`J \in M_n(R)`$ be invertible, let $`J' = J.\mathrm{map}(f) \in M_n(S)`$, let $`g \in U(J')`$, and let $`M \in M_n(R)`$ satisfy $`M.\mathrm{map}(f) = g`$. Then there exists $`k \in U(J)`$ whose underlying matrix is $`M`$ and whose image under [`U.map f`](../definitions/grh_u_map.md) is $`g`$.

## Proof

By [compatibility of entrywise ring maps with conjugate-transpose congruence](../assets/grh_map_conj_transpose_mul_mul.md) and [membership](../assets/grh_mem_u.md) in $`U(J')`$,
```math
(M^* J M).\mathrm{map}(f) = g^* J' g = J' = J.\mathrm{map}(f).
```
Since $`f`$ is injective, $`M^* J M = J`$. Because $`J`$ is invertible, [the unitary group construction](../definitions/grh_u_of.md) gives an element $`k \in U(J)`$ with underlying matrix $`M`$. The entrywise map induced by $`f`$ sends $`k`$ to $`g`$ because $`M.\mathrm{map}(f) = g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L230-L232)

```lean
lemma mem_range_map (inj : Injective f) (hJ : IsUnit J) {J'} (h : J.map f = J') {g M}
  (e : M.map f = ↑g) : ∃ k, k.1.1 = M ∧ map f hf h k = g := ⟨of hJ _
  (map_injective inj (by grind [map_conjTranspose_mul_mul, mem_U])), rfl, Subtype.ext (ext e)⟩
```
