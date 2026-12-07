---
type: lemma
title: "Every chosen finite place lies above one of the two specified primes"
status: draft
source:
  kind: note
depends_on: [grh_pi_g_bar_mul_star]
uses_definitions: [grh_is_chosen, grh_parameters_2, grh_data_2, grh_data_e, grh_pi_g_bar, grh_g_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isChosen_iff"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "57-58"
  statement_hash: "4e7c1bfc7ed7"
  proof_hash: "65ac30f3a208"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, let $`K`$ be the quadratic field of $`P`$, and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$. For a finite place $`w`$ of $`E`$, write $`\mathfrak p_w`$ for its nonzero prime ideal in $`\mathcal O_E`$. Recall that $`w`$ is [chosen](../definitions/grh_is_chosen.md) if the complex conjugate of the image of $`\pi_G`$ under the canonical map $`\mathcal O_K\to\mathcal O_E`$ belongs to $`\mathfrak p_w`$. Write $`g_i\in\mathbb N`$ for the two primes of $`D`$ and let $`\iota\colon\mathbb N\to\mathcal O_E`$ be the canonical map. Then
```math
w\text{ is chosen}\quad\Longleftrightarrow\quad \exists i\in\{0,1\}\;\bigl(w\text{ is chosen}\ \land\ \iota(g_i)\in\mathfrak p_w\bigr).
```

## Proof

Let $`z=\overline{\pi_G}\in\mathcal O_E`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$, the conjugate used in the definition of a chosen place. By the [conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$ and the definition of the [product](../definitions/grh_g_prod.md) $`g=g_0g_1`$,
```math
z\overline z=\iota(g_0g_1)=\iota(g_0)\iota(g_1),
```
where the last equality uses multiplicativity of $`\iota`$. If $`w`$ is chosen, then $`z\in\mathfrak p_w`$. Closure of the ideal under multiplication by elements of $`\mathcal O_E`$ gives $`z\overline z\in\mathfrak p_w`$. Since $`\mathfrak p_w`$ is prime, the displayed identity implies that $`\iota(g_0)\in\mathfrak p_w`$ or $`\iota(g_1)\in\mathfrak p_w`$. In either case, the corresponding index witnesses the existential statement together with the original chosen-place hypothesis. Conversely, any witness to the existential statement gives that $`w`$ is chosen by the first conjunct.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L57-L58)

```lean
lemma isChosen_iff : D.IsChosen w ↔ ∃ i, D.IsChosen w ∧ ↑(D.g i) ∈ w.1 := by
  simpa using (w.2.2 <| mod_cast D.piGBar_mul_star ▸ mul_mem_right _ _ ·)
```
