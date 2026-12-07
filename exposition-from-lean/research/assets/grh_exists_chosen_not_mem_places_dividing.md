---
type: lemma
title: "A chosen finite place above one of the primes of the data and away from ℓ"
status: draft
source:
  kind: note
depends_on: [grh_q_eq_g]
uses_definitions: [grh_is_chosen, grh_places_above_g, grh_chosen_equiv, grh_parameters_2, grh_data_2, grh_chosen_place, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_chosen_notMem_placesDividing"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "33-36"
  statement_hash: "c02cb778bcc1"
  proof_hash: "edac862d7b5a"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`\ell\in\mathbb N`$ be prime. Let $`E`$ be the CM field of $`D`$, let $`g_0,g_1`$ be the two primes of $`D`$, and let $`a=\overline{\pi_G}\in\mathcal O_E`$ be the complex conjugate of the image of the level element $`\pi_G\in\mathcal O_K`$ under the natural map to $`\mathcal O_E`$, where $`K`$ is the quadratic field of $`P`$. For a finite place $`w`$ of $`E`$, write $`\mathfrak p_w`$ for its nonzero prime ideal and $`q(w)=\#(\mathcal O_E/\mathfrak p_w)`$ for its absolute norm. There exist a finite place $`w`$ of $`E`$ and an index $`i\in\{0,1\}`$ such that

```math
a\in\mathfrak p_w,\qquad (\exists j\in\{0,1\}\; g_j\in\mathfrak p_w),\qquad \ell\notin\mathfrak p_w,\qquad q(w)=g_i.
```

Natural numbers in ideal membership conditions are viewed in $`\mathcal O_E`$.

## Proof

Since $`g_0\ne g_1`$, at least one index $`i\in\{0,1\}`$ satisfies $`g_i\ne\ell`$. Apply the [chosen bijection](../definitions/grh_chosen_equiv.md) $`v\mapsto\mathfrak p_{i,v}`$ for this index to the identity in the group of infinite places of $`E`$. By the definition of its target, the set $`\mathcal P_i`$ of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$, the image gives a finite place $`w`$ with $`a\in\mathfrak p_w`$ and $`g_i\in\mathfrak p_w`$. Thus $`w`$ is chosen, and $`i`$ witnesses that $`w`$ lies above one of the two primes of the data.

The primality of $`g_i`$ and the containment $`g_i\in\mathfrak p_w`$ give characteristic $`g_i`$ for $`\mathcal O_E/\mathfrak p_w`$ by the characteristic of the quotient at a finite place. If $`\ell`$ belonged to $`\mathfrak p_w`$, the same lemma, applied using the primality of $`\ell`$, would give characteristic $`\ell`$ for this quotient. Uniqueness of the characteristic would give $`g_i=\ell`$, a contradiction. Hence $`\ell\notin\mathfrak p_w`$. Finally, [the absolute norm of a finite place above a designated prime](grh_q_eq_g.md), applied to $`g_i\in\mathfrak p_w`$, gives $`q(w)=g_i`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L33-L36)

```lean
lemma exists_chosen_notMem_placesDividing :
    ∃ w i, D.IsChosen w ∧ w ∈ placesAboveG D \ placesDividing _ ℓ ∧ w.q = D.g i :=
  (D.g_injective.exists_ne ℓ).elim fun i h ↦ ⟨_, i, (D.chosenEquiv i 1).2.imp_right fun b ↦
  ⟨⟨⟨i, b⟩, h ∘ (FinPlace.charP_quotient _ b).eq _ ∘ FinPlace.charP_quotient _⟩, D.q_eq_g b⟩⟩
```
