---
type: lemma
title: "The conjugate of πG divides the grid-level generator"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_pi_g_bar, grh_grid_level_gen, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piGBar_dvd_gridLevelGen"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "142-142"
  statement_hash: "69fe8a4d32d6"
  proof_hash: "9917f7f9e1d1"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$; let $`K`$ be the quadratic field of $`P`$ and $`E`$ the CM field of $`D`$, the field of $`P`$ at the exponent $`s`$ of $`D`$. Let $`\iota:\mathcal O_K\to\mathcal O_E`$ be the canonical algebra map, let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$, and let $`\overline{\pi_G}=\overline{\iota(\pi_G)}`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$. Then $`\overline{\pi_G}`$ divides the [grid-level generator](../definitions/grh_grid_level_gen.md) $`\overline{\pi_G}^{\,b_1}`$ in the ring of integers $`\mathcal O_E`$.

## Proof

The number $`1`$ has upper logarithmic exponent $`0`$ by [the constant rule, part 3](grh_has_log_bound_rules.md), and the rounded weight $`b_1`$ has lower logarithmic exponent $`\log b-2`$ by [the scale bound, part 19](grh_has_log_bound_scales.md). The [admissibility conditions](../definitions/grh_data_2.md) give $`22\le s\le 32\log x`$, since $`s=22(e+1)`$ for some $`e\in\mathbb N`$. They also give $`\log b\ge 10^6\log x_1\ge 10^{12}\log x`$, so $`\log b\ge 10^{12}\cdot 22/32>2`$. Thus $`0<\log b-2`$, and [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$, hence $`b_1\ne 0`$. Since $`b_1`$ is a natural number, there is a $`k\in\mathbb N`$ with $`b_1=k+1`$. By the definition of the [grid-level generator](../definitions/grh_grid_level_gen.md),

```math
\overline{\pi_G}^{\,b_1}=\overline{\pi_G}^{\,k+1}=\overline{\pi_G}\,\overline{\pi_G}^{\,k}.
```

The power $`\overline{\pi_G}^{\,k}`$ belongs to $`\mathcal O_E`$ and witnesses the divisibility.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L142-L142)

```lean
lemma piGBar_dvd_gridLevelGen : D.piGBar ∣ gridLevelGen := by simp [NeZero.ne]
```
