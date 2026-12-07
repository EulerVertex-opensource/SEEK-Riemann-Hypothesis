---
type: lemma
title: "Upper bound of twice the scale $b$ for the weights"
status: draft
source:
  kind: note
depends_on: [grh_w_le_nominal_weight_add, grh_nominal_weight_add_le]
uses_definitions: [grh_data_w, grh_data_b, grh_parameters_2, grh_data_2, grh_data_e, grh_nominal_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.w_le_two_mul_b"
  module: "New.Data.Weights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Weights.lean"
  lines: "40-41"
  statement_hash: "95082214d949"
  proof_hash: "7ea777a124ec"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`j\in\mathbb N`$ satisfy $`j\le 2m`$, where $`m`$ is the number of theta lifts of $`D`$. Then for every infinite place $`\sigma`$ of the [cyclotomic field](../definitions/grh_data_e.md) $`E`$ of $`D`$, the natural-number [weight](../definitions/grh_data_w.md) $`w_j(\sigma)`$ satisfies

```math
w_j(\sigma)\le 2b,
```

where $`w_j(\sigma)`$ is viewed as a real number and $`b=\exp(\log b)`$ is the [scale](../definitions/grh_data_b.md) $`b`$.

## Proof

Fix an infinite place $`\sigma`$ of $`E`$, let $`w^{\mathrm{nom}}(\sigma)`$ be its [nominal weight](../definitions/grh_nominal_weight.md), and write $`x=\exp(\log x)`$. The [bound for the excess over the nominal weight](grh_w_le_nominal_weight_add.md), applied to $`D`$, the hypothesis $`j\le 2m`$, and $`\sigma`$, gives

```math
w_j(\sigma)\le w^{\mathrm{nom}}(\sigma)+x^{42}.
```

The [upper bound for the nominal weight plus](grh_nominal_weight_add_le.md) $`x^{42}`$, applied to the same $`D`$ and $`\sigma`$, gives

```math
w^{\mathrm{nom}}(\sigma)+x^{42}\le 2b.
```

The two inequalities have the same intermediate real quantity. Transitivity of the real order gives $`w_j(\sigma)\le 2b`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L40-L41)

```lean
/-- For j ≤ 2m and every infinite place σ of E, the weight w_j(σ) is at most 2b. -/
lemma w_le_two_mul_b :
  D.w j σ ≤ 2 * D.b := by grw [w_le_nominalWeight_add _ hj, nominalWeight_add_le]
```
