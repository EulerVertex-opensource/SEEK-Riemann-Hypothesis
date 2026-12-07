---
type: definition
title: "Projection from indexed chosen places to finite places"
status: draft
depends_on: [grh_chosen_place, grh_parameters_2, grh_data_2, grh_data_e, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.chosen"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "299-299"
  statement_hash: "d4d044c8ecdf"
  proof_hash: "e1c985d9525e"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and let $`D`$ be [admissible data](grh_data_2.md) for $`P`$. Let $`K`$ be the quadratic field of $`P`$ and $`E`$ the [CM field](grh_data_e.md) of $`D`$. Let $`\Sigma_f`$ denote the set of finite places of $`E`$, the height-one spectrum of $`\mathcal O_E`$, whose points correspond to the nonzero prime ideals of $`\mathcal O_E`$. For a finite place $`w`$, write $`\mathfrak p_w`$ for its prime ideal. Let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be the canonical map, and let $`\overline{\pi_G}=\overline{\iota(\pi_G)}`$ be the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$, where the bar denotes complex conjugation on $`\mathcal O_E`$. For each $`i\in\{0,1\}`$, let $`g_i`$ be the $`i`$-th level prime of $`D`$ and let $`\mathcal P_i`$ be the set of [chosen places above](grh_chosen_place.md) $`g_i`$:

```math
\mathcal P_i=\{w\in\Sigma_f\mid \overline{\pi_G}\in\mathfrak p_w\text{ and }g_i\cdot 1_{\mathcal O_E}\in\mathfrak p_w\}.
```

The projection from indexed chosen places to finite places is the map $`\bigsqcup_{i\in\{0,1\}}\mathcal P_i\to\Sigma_f`$ that sends an indexed chosen place to its underlying finite place. We write it as

```math
(i,w)\longmapsto w.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L299-L299)

```lean
/-- The map sending a pair (i, w), with w in the i-th family of places above g, to the
underlying finite place w of E. -/
def chosen (x : Σ i, D.ChosenPlace i) := x.2.1
```
