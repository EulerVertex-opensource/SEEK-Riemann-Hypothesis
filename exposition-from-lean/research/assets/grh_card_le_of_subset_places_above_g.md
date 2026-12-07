---
type: lemma
title: "Cardinality bound for finite sets of places above the two distinguished primes"
status: draft
source:
  kind: note
depends_on: [grh_is_chosen_star_iff, grh_card_chosen_place, grh_range_chosen]
uses_definitions: [grh_data_2, grh_places_above_g, grh_data_f]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "card_le_of_subset_placesAboveG"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "28-31"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) with $`f`$ [infinite places](../definitions/grh_data_f.md), and let $`T`$ be a finite set of finite places of the [CM field attached to the datum](../definitions/grh_data_e.md) contained in the set of [places above the two distinguished primes](../definitions/grh_places_above_g.md) $`g_0, g_1`$. Then
```math
|T| \le 4f.
```

## Proof

Take two copies of the pairs $`(i,v)`$ with $`v`$ chosen above $`g_i`$. Send $`(i,v)`$ to $`v`$ on the first copy and to its conjugate $`\bar v`$ on the second. The ideal $`\mathfrak p_{\bar v}`$ is the inverse image of $`\mathfrak p_v`$ under conjugation. Since conjugation fixes the integer $`g_i`$, we have $`g_i\in\mathfrak p_{\bar v}`$ if and only if $`g_i\in\mathfrak p_v`$, so both images lie above $`g_i`$.

Now take any $`w`$ above $`g_i`$. By the [range of the chosen-place projection](grh_range_chosen.md), the first copy covers the chosen places, and if $`w`$ is chosen then $`(i,w)`$ maps to $`w`$. If $`w`$ is unchosen, the [conjugation characterization of chosen places](grh_is_chosen_star_iff.md) applies because $`g_i\in\mathfrak p_w`$. Thus $`\bar w`$ is chosen above the same $`g_i`$, and $`(i,\bar w)`$ in the second copy maps to $`\overline{\bar w}=w`$. The two copies therefore cover $`T`$. By the [cardinality of the chosen places](grh_card_chosen_place.md) (there are $`f`$ chosen places above each of $`g_0`$ and $`g_1`$, giving $`2f`$ chosen places in total), this domain has size $`2 \cdot (2f) = 4f`$, so $`|T| \le 4f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L28-L31)

```lean
lemma card_le_of_subset_placesAboveG {T : Finset (FinPlace D.E)} (s : ↑T ⊆ placesAboveG D) :
    #T ≤ 4 * D.f := (univ.card_le_card_of_surjOn (D.chosen ⊕ᵥ star ∘ D.chosen) (s.trans fun _ ⟨_,
  a⟩ ↦ by simp [Set.range_comp, range_chosen, D.isChosen_star_iff a, em])).trans
  (by simp +arith [card_chosenPlace])
```
