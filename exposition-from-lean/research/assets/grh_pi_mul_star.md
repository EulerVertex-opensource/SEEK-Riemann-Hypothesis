---
type: lemma
title: "The chosen algebraic integer times its conjugate equals the level"
status: draft
source:
  kind: note
depends_on: [grh_exists_pi_mul_star]
uses_definitions: [grh_data_pi, grh_data_n_2, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.π_mul_star"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "182-182"
  statement_hash: "d1f32d070cf7"
  proof_hash: "8640a70626a0"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, let $`N\in\mathbb N`$ be the [chosen prime level](../definitions/grh_data_n_2.md), and let $`\pi\in\mathcal O_E`$ be the [chosen algebraic integer](../definitions/grh_data_pi.md). Then in the ring of integers $`\mathcal O_E`$,

```math
\pi\overline{\pi}=N\cdot 1_{\mathcal O_E},
```

where the bar denotes the CM complex conjugation on $`\mathcal O_E`$.

## Proof

Fix $`P`$ and $`D`$. The involution of $`\mathcal O_E`$ is the restriction of the complex conjugation of the CM field $`E`$, so it sends $`x`$ to $`\overline{x}`$ for every $`x\in\mathcal O_E`$. [The existence of an algebraic integer whose product with its conjugate](grh_exists_pi_mul_star.md) is $`N`$ gives a witness to

```math
\exists x\in\mathcal O_E,\qquad x\overline{x}=N\cdot 1_{\mathcal O_E}.
```

By definition, $`\pi`$ is the witness selected from this very existence statement. Hence $`\pi\overline{\pi}=N\cdot 1_{\mathcal O_E}`$, which is the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L182-L182)

```lean
/-- The chosen integer π of E satisfies ππ̄ = N, where N is the level and the bar is complex
conjugation. -/
lemma π_mul_star : D.π * star D.π = D.N := by grind [π]
```
