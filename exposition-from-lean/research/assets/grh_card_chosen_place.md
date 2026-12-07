---
type: lemma
title: "The number of chosen finite places above each prime"
status: draft
source:
  kind: note
depends_on: [grh_nonempty_infinite_place_equiv_fin_place, grh_exists_cofactor]
uses_definitions: [grh_chosen_place, grh_data_f, grh_chosen_equiv, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_chosenPlace"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "23-24"
  statement_hash: "f80c19412556"
  proof_hash: "693223d633a1"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$ with exponent $`s`$, and let $`i\in\{0,1\}`$. Write $`E=E(P,s)`$ for the cyclotomic number field attached to $`D`$, $`g_i`$ for the $`i`$-th level prime of $`D`$, and $`\overline{\pi_G}`$ for the complex conjugate of the image of the level element $`\pi_G\in\mathcal O_K`$ in $`\mathcal O_E`$. Then
```math
\#\{\mathfrak p\subset\mathcal O_E : \mathfrak p\text{ is a nonzero prime ideal},\ \overline{\pi_G}\in\mathfrak p,\ g_i\in\mathfrak p\}
=\#V_E^\infty=f,
```
where $`g_i`$ is viewed in $`\mathcal O_E`$, $`V_E^\infty`$ denotes the set of infinite places of $`E`$, and $`f`$ is the [number of infinite places](../definitions/grh_data_f.md) attached to $`D`$.

## Proof

Fix $`P`$, $`D`$, and $`i`$, and put $`p=g_i`$ and $`a=\overline{\pi_G}`$. By the requirements on $`D`$, $`p`$ is prime and $`p\equiv 1\pmod{N_1(P,s)\,d}`$. By [the existence of a coprime cofactor](grh_exists_cofactor.md), there is a natural number $`c`$ coprime to $`p`$ such that $`a\overline a=pc`$ in $`\mathcal O_E`$, with $`p`$ and $`c`$ viewed in that ring. Thus the result giving [a bijection between infinite places and finite places](grh_nonempty_infinite_place_equiv_fin_place.md), applied with exponent $`s`$, prime $`p`$, and element $`a`$, supplies a bijection from the infinite places of $`E`$ to the finite places whose ideals contain both $`a`$ and $`p`$. The latter set is exactly the set $`\mathcal P_i`$ of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$, and the [chosen bijection](../definitions/grh_chosen_equiv.md) $`v\mapsto\mathfrak p_{i,v}`$ selects such a bijection. The two finite sets therefore have equal cardinalities. Reading that equality with the cardinality of the chosen places on the left and using the definition of $`f`$ gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L23-L24)

```lean
/-- For each i ∈ {0, 1}, the number of chosen places of E above g_i equals f, the number of
infinite places of E. -/
lemma card_chosenPlace : Fintype.card (D.ChosenPlace i) = D.f :=
  (Fintype.card_congr (D.chosenEquiv i)).symm
```
