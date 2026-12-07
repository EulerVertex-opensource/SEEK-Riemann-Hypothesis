---
type: definition
title: "Chosen finite places above $g_i$"
status: draft
depends_on: [grh_pi_g_bar, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ChosenPlace"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "45-45"
  statement_hash: "d3cc1354b102"
  proof_hash: "6972847dfd8d"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md), let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, and let $`i\in\{0,1\}`$. Let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, the cyclotomic extension of $`K`$ obtained by adjoining a primitive $`N_1`$-th root of unity. Write $`\mathcal O_K`$ and $`\mathcal O_E`$ for the rings of integers, let $`\iota:\mathcal O_K\to\mathcal O_E`$ be the induced algebra map, and let $`\overline{\pi_G}=\overline{\iota(\pi_G)}`$ be the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$, where the bar denotes complex conjugation on $`\mathcal O_E`$. Let $`g_i`$ be the $`i`$-th level prime of $`D`$, viewed in $`\mathcal O_E`$ via the canonical map from $`\mathbb N`$. We write $`\mathcal P_i`$ for the set of chosen places above $`g_i`$:

```math
\mathcal P_i=\bigl\{\mathfrak p\subseteq\mathcal O_E : \mathfrak p\text{ is a nonzero prime ideal},\ \overline{\pi_G}\in\mathfrak p\ \text{and}\ g_i\in\mathfrak p\bigr\}.
```

An element of $`\mathcal P_i`$ is a finite place of $`E`$, that is, an element of $`\Sigma_f`$ represented by its nonzero prime ideal $`\mathfrak p`$, satisfying the two membership conditions.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L45-L45)

```lean
/-- The chosen places above the prime g_i: the finite places of E dividing both g_i and the complex
conjugate of the element piG ∈ 𝓞_K of norm g₀g₁. -/
protected abbrev ChosenPlace i := {w : FinPlace _ // D.piGBar ∈ w.1 ∧ ↑(D.g i) ∈ w.1}
```
