---
type: lemma
title: "Positivity of the rank"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_le_of_has_log_bound, grh_le_m]
uses_definitions: [grh_data_k, grh_parameters_2, grh_data_2, grh_has_log_lower, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.k_pos"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "197-197"
  statement_hash: "21e7307437d9"
  proof_hash: "7156db1e91a8"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, the natural-number [rank](../definitions/grh_data_k.md) $`k=\max\{r+1-m,0\}`$ of $`D`$ is strictly positive.

## Proof

Write $`L=\log x`$ for the stored logarithm of the scale $`x`$ of $`D`$. The power condition on $`m`$ gives $`s=22(e+1)\ge22`$ for a natural number $`e`$. Since $`s\le32L`$, we have $`L\ge11/16`$. The scale inequalities give $`\log b\ge10^6\log x_1\ge10^{12}L>27`$. Since $`\exp(1)<3`$, we have $`\exp(\exp(1))<27`$. Taking logarithms twice gives $`L\ge100\log\log b>100`$.

View the natural numbers in the following bounds as real numbers. The upper exponent of $`m`$ is $`L/2+2`$, and the lower exponent of $`r`$ is $`5L`$, by [parts 4 and 5 of the bounds for the datum](grh_has_log_bound_scales.md). The numeral $`2`$ has upper exponent $`2`$ and lower exponent $`0`$ by the [numeral rule, part 2](grh_has_log_bound_rules.md). Its reciprocal has lower exponent $`-2`$ by the [reciprocal rule, part 8](grh_has_log_bound_rules.md), so $`r/2`$ has lower exponent $`5L-2`$ by the [quotient rule, part 9](grh_has_log_bound_rules.md). Since $`L>100`$, we have $`L/2+2<5L-2`$, and the [weak logarithmic comparison](grh_le_of_has_log_bound.md) gives $`m\le r/2`$.

As $`r\ge0`$, this gives $`m\le r+1`$, so the real value of $`k`$ is $`r+1-m`$ by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The [lower bound on the number of lifts](grh_le_m.md) gives $`m\ge10000\ge1`$. Hence $`r/2\le k\le r`$. In particular, $`\exp(5L-2)\le r/2\le k`$, giving the [logarithmic lower bound](../definitions/grh_has_log_lower.md) with exponent $`5L-2`$ in the [rank bound, part 7](grh_has_log_bound_scales.md).

The numeral $`1`$ has upper exponent $`0`$ by the [constant rule, part 3](grh_has_log_bound_rules.md). Since $`0<5L-2`$, the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le k`$, equivalently $`0< k`$ in $`\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L197-L197)

```lean
@[simp] lemma k_pos : 0 < D.k := D.nat_le_of_hasLogBound
```
