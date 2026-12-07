---
type: lemma
title: "Logarithmic bounds for nominal weights and lift weights"
status: draft
source:
  kind: note
depends_on: [grh_nominal_weight_mem_icc, grh_has_log_bound_scales, grh_w_le_two_mul_b, grh_has_log_bound_rules, grh_has_log_upper_of_le_of_nonneg]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_phi, grh_data_x_2, grh_data_x1, grh_data_b, grh_data_a, grh_nominal_weight, grh_data_w, grh_data_h2]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "HasLogBound instances"
  module: "New.Data.Weights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Weights.lean"
  lines: "18-47"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`\sigma`$ be any [infinite place](../definitions/grh_data_phi.md) of the field of $`D`$. Write $`x`$, $`x_1`$ and $`b`$ for its [first](../definitions/grh_data_x_2.md), [second](../definitions/grh_data_x1.md) and [weight](../definitions/grh_data_b.md) scales. Let $`a`$ be the [rounded parameter](../definitions/grh_data_a.md). At $`\sigma`$ the [nominal weight](../definitions/grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ equals $`a/x`$ on the thick places and $`a/x_1`$ elsewhere. Write $`w_j(\sigma)`$ for the [lift weight](../definitions/grh_data_w.md) with natural index $`j`$.

1. The nominal weight at $`\sigma`$ has upper exponent $`\log b+1`$ and lower exponent $`\log b-\log x_1`$.

2. The initial lift weight $`w_0(\sigma)`$ has upper exponent $`2+\log b`$.

3. For every natural index $`j`$, if $`w^{\mathrm{nom}}(\sigma)`$ has lower exponent $`\ell`$, then $`w_j(\sigma)`$ has lower exponent $`\ell`$.

## Proof

1. The [nominal-weight interval](grh_nominal_weight_mem_icc.md) places $`w^{\mathrm{nom}}(\sigma)`$ between $`a/x_1`$ and $`a/x`$. By the [rounded-parameter bound](grh_has_log_bound_scales.md), $`xb\le a\le e\,xb`$. Since $`x\ge1`$, the lower endpoint is at least $`b/x_1=e^{\log b-\log x_1}`$. The upper endpoint is at most $`eb=e^{\log b+1}`$.

2. Apply the [bound on lift weights through index](grh_w_le_two_mul_b.md) $`2m`$ at $`j=0`$ to get $`w_0(\sigma)\le2b`$, where $`m`$ is the number of lifts. The weight is nonnegative. The [numeral, exponential and product rules](grh_has_log_bound_rules.md) give $`2b`$ upper exponent $`2+\log b`$. Transfer it by [monotonicity for nonnegative reals](grh_has_log_upper_of_le_of_nonneg.md).

3. The weight construction gives $`w^{\mathrm{nom}}(\sigma)\le w_j(\sigma)-h_2`$, where the [half-gap](../definitions/grh_data_h2.md) $`h_2`$ is nonnegative. Thus $`e^\ell\le w^{\mathrm{nom}}(\sigma)\le w_j(\sigma)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L18-L19)

```lean
instance {u} : D.HasLogBound u (D.nominalWeight σ) (D.logB + ite u 1 (-D.logX₁)) :=
  .of_mem_Icc _ _ (nominalWeight_mem_Icc ..)
```

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L43-L47)

```lean
instance : D.HasLogUpper (D.w 0 σ) (2 + D.logB) :=
  hasLogUpper_of_le_of_nonneg (D.w_le_two_mul_b bot_le _)

instance {l} [D.HasLogLower (D.nominalWeight σ) l] :
  D.HasLogLower (D.w j σ) l := by grind [HasLogBound, D.nominalWeight_le_w_sub j σ]
```
