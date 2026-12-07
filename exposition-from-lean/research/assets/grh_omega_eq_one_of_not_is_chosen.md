---
type: lemma
title: "The residue character is trivial at every unchosen finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_chosen, grh_data_omega, grh_parameters_2, grh_data_2, grh_data_e, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.omega_eq_one_of_not_isChosen"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "82-82"
  statement_hash: "a4949490902b"
  proof_hash: "a4fd7e6e62bc"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$. Let $`w`$ be a finite place of $`E`$, with corresponding nonzero prime ideal $`\mathfrak p_w\subset\mathcal O_E`$ and residue field $`k_w`$ of the completion $`E_w`$. Write $`\pi_G\in\mathcal O_K`$ for the level element of $`D`$, viewed in $`\mathcal O_E`$ via the canonical algebra map. If its [complex conjugate](../definitions/grh_pi_g_bar.md) $`\overline{\pi_G}`$ does not belong to $`\mathfrak p_w`$, then the complex-valued multiplicative [residue character](../definitions/grh_data_omega.md) $`\omega_w`$ is the identity among the multiplicative characters $`k_w\to\mathbb C`$. It takes the value $`1`$ on $`k_w^\times`$ and the value $`0`$ at $`0`$.

## Proof

By the definitions of $`\overline{\pi_G}`$ and of [chosen places](../definitions/grh_is_chosen.md), the place $`w`$ is chosen exactly when $`\overline{\pi_G}\in\mathfrak p_w`$. By the definition of the residue characters, at a chosen place the character is the $`M`$-th power of a selected character of order $`M^2`$, where $`M=M_\omega=(N_0d)^{s+6}`$ and $`s`$ is the tower exponent of $`D`$, and at an unchosen place it is the identity character. The hypothesis rules out membership in $`\mathfrak p_w`$, so the defining case distinction takes its second case and gives $`\omega_w=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L82-L82)

```lean
@[simp] lemma omega_eq_one_of_not_isChosen : ¬D.IsChosen w → D.ω w = 1 := (dite_eq_right ·)
```
