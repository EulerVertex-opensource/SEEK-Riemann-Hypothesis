---
type: lemma
title: "The conjugate of a chosen finite place is not chosen"
status: draft
source:
  kind: note
depends_on: [grh_is_chosen_iff, grh_is_chosen_star_iff]
uses_definitions: [grh_parameters_2, grh_data_2, grh_is_chosen]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsChosen.not_star"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "81-82"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) for $`P`$ with CM field $`E`$, and let $`w`$ be a finite place of $`E`$. Write $`\bar w`$ for the conjugate place, the inverse image of $`w`$ under complex conjugation on $`\mathcal O_E`$. If $`w`$ is [chosen](../definitions/grh_is_chosen.md) for $`D`$, then $`\bar w`$ is not chosen for $`D`$.

## Proof

Suppose that $`w`$ is chosen. By the [description of chosen places through the level primes](grh_is_chosen_iff.md), the image of one of the two primes $`g_i`$ of $`D`$ lies in $`\mathfrak p_w`$. For such a place, [the conjugate place is chosen exactly when](grh_is_chosen_star_iff.md) $`w`$ is not. Since $`w`$ is chosen, $`\bar w`$ is not.

## Formalization

```lean
lemma IsChosen.not_star : D.IsChosen w →
  ¬D.IsChosen (star w)
```
