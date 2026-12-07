---
type: lemma
title: "Nonnegativity of the nominal weight at an infinite place"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_pos, grh_nominal_weight_mem_icc, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_has_log_bound_weights]
uses_definitions: [grh_nominal_weight, grh_parameters_2, grh_data_2, grh_data_e, grh_has_log_bound, grh_data_b]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nominalWeight_nonneg"
  module: "New.Data.Weights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Weights.lean"
  lines: "21-21"
  statement_hash: "c7f9f72e0db2"
  proof_hash: "221dec826c25"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, and every infinite place $`\sigma\in\Phi`$ of the [cyclotomic field](../definitions/grh_data_e.md) $`E=E(P,s)`$, where $`s`$ is the tower exponent of $`D`$, the real [nominal weight](../definitions/grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ is nonnegative. Here $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ if $`\sigma\in \mathrm{Thick}`$ and $`a/x_1`$ otherwise, with the natural number $`a`$ of $`D`$ viewed as a real number and with $`x=\exp(\log x)`$ and $`x_1=\exp(\log x_1)`$.

## Proof

Fix $`P`$, $`D`$, and $`\sigma`$ as in the statement, and write $`b=\exp(\log b)`$ for the [weight scale](../definitions/grh_data_b.md) of $`D`$. The [nominal-weight interval](grh_nominal_weight_mem_icc.md) applies to this admissible datum and infinite place, giving $`a/x_1\le w^{\mathrm{nom}}(\sigma)\le a/x`$.

The [rounded-parameter bounds, part 18](grh_has_log_bound_scales.md) give $`a`$ lower exponent $`\log b+\log x`$ and upper exponent $`\log b+\log x+1`$. Since $`x`$ and $`x_1`$ are the exponentials in the statement, the [exponential, reciprocal and quotient rules, parts 4 and 7–9](grh_has_log_bound_rules.md) give $`a/x_1`$ lower exponent $`\log b+\log x-\log x_1`$ and $`a/x`$ upper exponent $`\log b+1`$. The datum satisfies $`0\le s\le 32\log x`$, so the lower endpoint exponent is at least $`\log b-\log x_1`$. Monotonicity of the exponential and the lower endpoint inequality therefore give the type-false [logarithmic bound](../definitions/grh_has_log_bound.md) stated in [part 1 of the nominal-weight bounds](grh_has_log_bound_weights.md), namely

```math
\exp\bigl(\log b-\log x_1\bigr)\le w^{\mathrm{nom}}(\sigma).
```

The real exponential is strictly positive at every real argument. Combining this positivity with the displayed lower bound gives $`0< w^{\mathrm{nom}}(\sigma)`$, which is [positivity under a logarithmic lower bound](grh_has_log_bound_pos.md). Hence $`0\le w^{\mathrm{nom}}(\sigma)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L21-L21)

```lean
@[simp, bound] lemma nominalWeight_nonneg : 0 ≤ D.nominalWeight σ := (HasLogBound.pos D).le
```
