---
type: definition
title: "Chosen algebraic integer whose product with its conjugate is the level"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.π"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "178-178"
  statement_hash: "85499413c118"
  proof_hash: "b7199bf5b7fc"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D`$ for $`P`$, let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, the cyclotomic extension of $`K`$ obtained by adjoining a primitive $`N_1`$-th root of unity. Let $`N\in\mathbb N`$ be the [chosen prime level](grh_data_n_2.md). We write $`\pi\in\mathcal O_E`$ for the element selected by choice from [the existence of an algebraic integer whose product with its conjugate](../assets/grh_exists_pi_mul_star.md) is $`N`$, so that

```math
\pi\,\overline{\pi}=N\cdot 1_{\mathcal O_E}.
```

Here $`\mathcal O_E`$ is the ring of integers of $`E`$, the bar denotes its complex conjugation involution, and the right-hand side is the image of $`N`$ under the canonical map $`\mathbb N\to\mathcal O_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L178-L178)

```lean
/-- A chosen integer π of E with ππ̄ = N, the level. -/
def π := D.exists_pi_mul_star.choose
```
