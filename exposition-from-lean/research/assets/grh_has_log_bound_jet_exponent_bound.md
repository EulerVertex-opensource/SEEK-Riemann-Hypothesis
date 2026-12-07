---
type: lemma
title: "Logarithmic upper bound for the ceiling logarithm at a prime"
status: draft
source:
  kind: note
depends_on: [grh_has_log_bound_scales, grh_has_log_bound_rules, grh_nat_le_of_has_log_bound, grh_has_log_upper_of_le]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_x1, grh_ceil_log_m, grh_data_x_2]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "Data.instUbCastRealRrLogLx₁"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "15-17"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`m`$ be the number of lifts, $`s`$ the tower exponent and $`x_1`$ the [second scale](../definitions/grh_data_x1.md) of $`D`$. For a prime $`p\in\mathbb N`$, write $`r_p`$ for the [natural ceiling logarithm](../definitions/grh_ceil_log_m.md) of $`m`$ to base $`p`$, the least natural $`a`$ such that $`m\le p^a`$.

1. The real cast of $`r_p`$ has upper exponent $`\log(\log x_1)`$ for every prime $`p`$.

## Proof

1. Put $`\xi=\log x`$ for the [first scale](../definitions/grh_data_x_2.md) of the datum. The [lift-count and power-of-two bounds](grh_has_log_bound_scales.md) give $`m`$ upper exponent $`\xi/2+2`$ and $`2^s=m^{22}`$ lower exponent $`11\xi`$ by the [power rule](grh_has_log_bound_rules.md). Since $`\xi/2+2<11\xi`$, [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`m\le2^s`$. Primality gives $`2\le p`$, hence $`m\le p^s`$ and $`r_p\le s`$. The same scale bounds give $`s`$ upper exponent $`\log(\log x_1)`$. Apply [upper-bound transfer for natural numbers](grh_has_log_upper_of_le.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L15-L17)

```lean
instance Data.instUbCastRealRrLogLx₁ [hq : Fact p.Prime] :
  D.HasLogUpper (D.ceilLogM p) (log D.logX₁) := D.hasLogUpper_of_le
  (A := D.s) (clog_le_of_le_pow (by grw [← hq.1.two_le]; use D.nat_le_of_hasLogBound))
```
