---
type: lemma
title: "Product of residue field sizes at the chosen finite places"
status: draft
source:
  kind: note
depends_on: [grh_q_eq_g, grh_card_chosen_place]
uses_definitions: [grh_data_chosen, grh_g_prod, grh_data_f, grh_chosen_place, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.prod_q_chosenPlace"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "38-39"
  statement_hash: "b314b05634f9"
  proof_hash: "9a9ffd500a91"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with exponent $`s`$. Let $`E=E(P,s)`$ be the number field attached to $`D`$, let $`f`$ be the [number of infinite places](../definitions/grh_data_f.md) of $`E`$, and write $`g_i`$ for the $`i`$-th level prime of $`D`$, $`i\in\{0,1\}`$. Let $`\overline{\pi_G}`$ be the complex conjugate in $`\mathcal O_E`$ of the image of the level element $`\pi_G\in\mathcal O_K`$ of $`D`$. For each $`i\in\{0,1\}`$, let $`C_i=\mathcal P_i`$ be the finite set of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$, the nonzero prime ideals $`\mathfrak p`$ of $`\mathcal O_E`$ containing both $`\overline{\pi_G}`$ and the image of $`g_i`$ in $`\mathcal O_E`$. Then the following equality holds in $`\mathbb N`$:

```math
\prod_{(i,\mathfrak p)\,:
\ i\in\{0,1\},\ \mathfrak p\in C_i}
  \bigl|\mathcal O_E/\mathfrak p\bigr|
  =(g_0g_1)^f.
```

## Proof

For each $`i\in\{0,1\}`$ and $`\mathfrak p\in C_i`$, the [projection to finite places](../definitions/grh_data_chosen.md) sends $`(i,\mathfrak p)`$ to the underlying finite place $`\mathfrak p`$. Its residue field cardinality $`q_{\mathfrak p}`$ is the absolute norm $`|\mathcal O_E/\mathfrak p|`$. Since the image of $`g_i`$ lies in $`\mathfrak p`$, [the absolute norm of a finite place above a designated prime](grh_q_eq_g.md) gives $`|\mathcal O_E/\mathfrak p|=g_i`$.

The index set is the disjoint union of the two families $`C_i`$, so the product over pairs is the product over $`i`$ of the products over $`C_i`$. The factors in each inner product are all $`g_i`$, so that product is $`g_i^{|C_i|}`$. By [the count of chosen places above each prime](grh_card_chosen_place.md), $`|C_i|=f`$ for each $`i`$. Hence

```math
\prod_{i\in\{0,1\}}\prod_{\mathfrak p\in C_i}
  \bigl|\mathcal O_E/\mathfrak p\bigr|
  =g_0^f g_1^f
  =(g_0g_1)^f,
```

where $`g_0g_1`$ is the [product](../definitions/grh_g_prod.md) $`g`$ of the two primes of $`D`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L38-L39)

```lean
lemma prod_q_chosenPlace : ∏ x, (D.chosen x).q = D.gProd ^ D.f := by simp [chosen,
  Fintype.prod_sigma, D.q_eq_g (_ : D.ChosenPlace _).2.2, card_chosenPlace, gProd, mul_pow]
```
