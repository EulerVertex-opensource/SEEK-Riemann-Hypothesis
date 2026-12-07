---
type: definition
title: "Order of the product of general linear groups at the chosen places"
status: draft
depends_on: [grh_data_t, grh_data_chosen, grh_parameters_2, grh_data_2, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.chosenGroupOrder"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "36-36"
  statement_hash: "eaa890000306"
  proof_hash: "d76ab353a426"
uses_definitions: []
---

## Statement

For a [parameter record](grh_parameters_2.md) $`P`$ and an [admissible datum](grh_data_2.md) $`D`$ for $`P`$, the natural number $`\#\mathcal G_{rt}`$ is the cardinality of the group of families of invertible matrices indexed by the chosen places, retaining their labels $`i\in\{0,1\}`$.

Precisely, let $`r`$ be the rank of $`D`$, put $`t=5r`$ (the [natural number](grh_data_t.md) $`t`$ of $`D`$), let $`E`$ be the field of $`D`$, and let $`\Sigma_f`$ be the set of finite places of $`E`$. Define
```math
I_D=\coprod_{i\in\{0,1\}}\left\{w\in\Sigma_f:\overline{\pi_G}\in\mathfrak p_w\ \text{and}\ g_i\in\mathfrak p_w\right\},
```
the domain of the [projection from indexed chosen places to finite places](grh_data_chosen.md) $`(i,w)\mapsto w`$. For $`x=(i,w)\in I_D`$, let $`k_x=k_w`$ be the residue field of the ring of integers of the completion of $`E`$ at $`w`$. We write $`\#\mathcal G_{rt}`$ for
```math
\#\mathcal G_{rt}
:=\#\left(\prod_{x\in I_D}\mathrm{GL}_{rt}(k_x)\right)\in\mathbb N.
```
Here the product is the group of all such families; matrix rows and columns are indexed by $`\{0,\ldots,rt-1\}`$. Here $`\mathfrak p_w`$ denotes the prime ideal of $`w`$, $`\overline{\pi_G}\in\mathcal O_E`$ is the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$, and the level prime $`g_i`$ of $`D`$ is viewed in $`\mathcal O_E`$. The cardinality is the usual one for a finite set and zero for an infinite set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L36-L36)

```lean
def chosenGroupOrder := Nat.card (∀ x, GL (Fin (D.r * D.t)) (ResField (D.chosen x))) deriving NeZero
```
