---
type: lemma
title: "Chosen level places lie above one of the two primes and have trivial tame character"
status: draft
source:
  kind: note
depends_on: [grh_level_norm_mem_and_not_mem_of_mem_q]
uses_definitions: [grh_data_2, grh_data_level_places, grh_is_chosen, grh_places_above_g, grh_data_chosen, grh_parameters_2, grh_data_tame_char, grh_level_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isChosen_chosenPlace"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "86-89"
  statement_hash: "29b415ffed58"
  proof_hash: "116736f4e78f"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) for $`P`$, and $`\vartheta`$ a [tame character](../definitions/grh_data_tame_char.md) for $`D`$, with residue characters $`\psi^\vartheta_w`$ and finite set of places $`Q_\vartheta`$. Let $`E`$ be the CM field of $`D`$. For a finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its prime ideal in $`\mathcal O_E`$. Write $`\overline{\pi_G}`$ for the complex conjugate of the image of the element $`\pi_G`$ of $`D`$ in $`\mathcal O_E`$, and write $`g_0,g_1`$ for the two level primes of $`D`$.

Let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md) over $`E`$ and suppose $`\mathsf P=\mathsf P_\vartheta`$, the [level places](../definitions/grh_data_level_places.md) of $`D`$ and $`\vartheta`$. For every $`i`$ in the chosen index set $`I_{\mathrm{ch}}`$ of $`\mathsf P`$, the chosen place $`w=w^{\mathrm{ch}}_i`$ satisfies

```math
\overline{\pi_G}\in\mathfrak p_w,
\qquad \psi^\vartheta_w=1,
\qquad \exists j\in\{0,1\}\;\; g_j\in\mathfrak p_w.
```

Here $`1`$ is the identity in the monoid of complex-valued multiplicative characters of the residue field at $`w`$, and $`g_j`$ is viewed as an element of $`\mathcal O_E`$.

## Proof

Substitute $`\mathsf P_\vartheta`$ for $`\mathsf P`$ using the given equality, so $`i`$ is an index in the chosen index set of that datum. By the definition of $`\mathsf P_\vartheta`$, the chosen indices are pairs $`(j,v)`$ with $`j\in\{0,1\}`$ and $`v`$ a finite place whose prime ideal contains both $`\overline{\pi_G}`$ and $`g_j`$. The chosen-place map is the [projection](../definitions/grh_data_chosen.md) $`(j,v)\mapsto v`$ to the underlying place. Thus, writing $`i=(j,v)`$, we have $`w=v`$. The defining conditions on $`v`$ give $`\overline{\pi_G}\in\mathfrak p_w`$ and $`g_j\in\mathfrak p_w`$. This $`j`$ witnesses membership in the set $`\mathcal P_{g_0g_1}`$ of [finite places above](../definitions/grh_places_above_g.md) $`g_0`$ or $`g_1`$.

If $`w\in Q_\vartheta`$, then the first alternative of the hypothesis of [the level norm membership and exclusion at tame places](grh_level_norm_mem_and_not_mem_of_mem_q.md) holds. Its second conclusion gives $`\overline{\pi_G}\notin\mathfrak p_w`$, contradicting the membership just established. Hence $`w\notin Q_\vartheta`$, and the definition of a tame character gives $`\psi^\vartheta_w=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L86-L89)

```lean
lemma isChosen_chosenPlace {P} {D : Data P} {ϑ L} (h : L = D.levelPlaces ϑ) i :
  D.IsChosen (L.chosenPlace i) ∧ ϑ.ψ (L.chosenPlace i) = 1 ∧
  L.chosenPlace i ∈ placesAboveG D := by rcases L, h with ⟨⟨⟩, ⟨⟩⟩; grind [Data.chosen,
  placesAboveG, → D.levelNorm_mem_and_notMem_of_mem_Q, Data.IsChosen, ϑ.5]
```
