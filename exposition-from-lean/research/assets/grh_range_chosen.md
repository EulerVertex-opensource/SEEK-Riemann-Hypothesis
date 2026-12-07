---
type: lemma
title: "The Range of the Chosen-Place Projection"
status: draft
source:
  kind: note
depends_on: [grh_is_chosen_iff]
uses_definitions: [grh_data_chosen, grh_is_chosen, grh_parameters_2, grh_data_2, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.range_chosen"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "59-60"
  statement_hash: "1cb6acb0a364"
  proof_hash: "8a7b4e8c36ce"
---

## Statement

Let $`P`$ be any [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be any [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the field of $`D`$ and write $`\Sigma_f`$ for the finite places of $`E`$, identified with the nonzero prime ideals of $`\mathcal O_E`$. Let $`\overline{\pi_G}`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of the level element $`\pi_G`$ of $`D`$ in $`\mathcal O_E`$. For each $`i\in\{0,1\}`$, let $`g_i`$ denote the image of the $`i`$-th level prime of $`D`$ in $`\mathcal O_E`$ and put $`C_i=\{w\in\Sigma_f:\overline{\pi_G}\in w\text{ and }g_i\in w\}`$. The [projection](../definitions/grh_data_chosen.md) $`\bigsqcup_{i\in\{0,1\}}C_i\to\Sigma_f`$ sends $`(i,w)`$ to $`w`$. Then its image is

```math
\Bigl\{w:(i,w)\in\textstyle\bigsqcup_{i\in\{0,1\}}C_i\Bigr\}=\{w\in\Sigma_f:\overline{\pi_G}\in w\}.
```

## Proof

Let $`w\in\Sigma_f`$. If $`w`$ lies in the image, there is a pair $`(i,v)`$ with $`v\in C_i`$ whose image is $`w`$. The map sends $`(i,v)`$ to $`v`$, so $`v=w`$. Membership in $`C_i`$ gives $`\overline{\pi_G}\in v`$, hence $`\overline{\pi_G}\in w`$.

Conversely, suppose $`\overline{\pi_G}\in w`$. This says exactly that $`w`$ is [chosen](../definitions/grh_is_chosen.md). By [the fact that every chosen finite place lies above one of the two specified primes](grh_is_chosen_iff.md), there is an $`i\in\{0,1\}`$ such that $`w`$ is chosen and $`g_i\in w`$. These are the two conditions for $`w\in C_i`$, so the tagged element $`(i,w)`$ belongs to the domain and maps to $`w`$. Thus $`w`$ lies in the image. The two sets have the same members, so they are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L59-L60)

```lean
lemma range_chosen : .range D.chosen =
  {w | D.IsChosen w} := by ext; rw [Set.mem_ofPred, isChosen_iff]; aesop
```
