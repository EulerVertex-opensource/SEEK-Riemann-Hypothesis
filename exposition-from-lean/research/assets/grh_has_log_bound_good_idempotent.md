---
type: lemma
title: "Logarithmic bounds for the number of hyperbolic planes"
status: draft
source:
  kind: note
depends_on: [grh_m_eq_two_mul_varrho_add_two, grh_le_m, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_x_2, grh_data_u3f1]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "HasLogBound instances"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "29-30"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`m`$ be the number of lifts and $`x`$ the [first scale](../definitions/grh_data_x_2.md) of $`D`$. Its [number of hyperbolic planes](../definitions/grh_data_u3f1.md) is $`\varrho=\lfloor m/2\rfloor-1`$ with subtraction in $`\mathbb N`$.

1. The upper exponent of $`\varrho`$ supplied by the datum is $`(\log x)/2+2`$ and the lower exponent is $`(\log x)/2-4`$.

## Proof

1. The [lift-count identity](grh_m_eq_two_mul_varrho_add_two.md) gives $`m=2\varrho+2`$, and [the lower estimate for the lift count](grh_le_m.md) gives $`10000\le m`$. Thus $`m/4\le\varrho\le m`$ as real numbers. The [bounds](grh_has_log_bound_scales.md) for $`m`$ place it between $`e^{(\log x)/2}`$ and $`e^{(\log x)/2+2}`$. For the lower endpoint, $`4\le e^4`$ gives $`e^{(\log x)/2-4}\le m/4`$ by the [reciprocal and product rules](grh_has_log_bound_rules.md). The upper endpoint inherits the upper bound of $`m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L29-L30)

```lean
instance {u} : D.HasLogBound u D.ϱ (D.logX / 2 + ite u 2 (-4)) := .of_mem_Icc (D.m / 4) D.m
    (by simpa [field] using mod_cast by grind [le_m])
```
