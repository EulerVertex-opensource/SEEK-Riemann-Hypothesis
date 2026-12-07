---
type: definition
title: "Finite places above the two distinguished primes"
status: draft
depends_on: [grh_data_e]
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "placesAboveG"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "28-28"
  statement_hash: "241a9b0957c1"
  proof_hash: "a6812d1f7d76"
---

## Statement

Let $`P`$ be admissible parameters, $`D`$ an admissible datum for $`P`$, and $`E`$ the [CM field](grh_data_e.md) of $`D`$. Write $`g_i\in\mathbb N`$ for $`i\in\{0,1\}`$ for the two primes of $`D`$. A finite place $`v`$ of $`E`$ is a nonzero prime ideal of the ring of integers $`\mathcal O_E`$; write $`\Sigma_f(E)`$ for the set of finite places and $`\mathfrak p_v`$ for the underlying nonzero prime ideal of $`v`$. We write $`\mathcal P_{g_0g_1}`$ for the set of finite places above $`g_0`$ or $`g_1`$:

```math
\mathcal P_{g_0g_1}=\bigl\{v\in\Sigma_f(E)\mid \exists i\in\{0,1\},\; g_i\cdot 1_{\mathcal O_E}\in\mathfrak p_v\bigr\}.
```

Here $`g_i\cdot 1_{\mathcal O_E}`$ is the image of the natural number $`g_i`$ in $`\mathcal O_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L28-L28)

```lean
/-- The set of finite places of E above one of the two primes g₀, g₁ of the data. -/
def placesAboveG := {v : FinPlace D.E | ∃ i, ↑(D.g i) ∈ v.1}
```
