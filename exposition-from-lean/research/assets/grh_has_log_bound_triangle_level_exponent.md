---
type: lemma
title: "Transfer of a logarithmic upper bound to the integer of a pair"
status: draft
source:
  kind: note
depends_on: [grh_has_log_upper_of_le]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_bound, grh_has_log_upper, grh_has_log_lower, grh_data_pair, grh_data_t]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "HasLogBound instances"
  module: "New.Exchange.TriangleLevelExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleLevelExponent.lean"
  lines: "48-48"
---

## Statement

**Setting.** Fix a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. A [logarithmic bound of type](../definitions/grh_has_log_bound.md) $`u`$ for a real quantity $`F`$ with exponent $`\ell`$ means the [upper bound](../definitions/grh_has_log_upper.md) $`|F|\le e^\ell`$ when $`u`$ is true and the [lower bound](../definitions/grh_has_log_lower.md) $`e^\ell\le F`$ when $`u`$ is false. Let $`p`$ be a [pair](../definitions/grh_data_pair.md) for $`D`$. Write $`z`$ for its natural-number parameter and $`t=5r`$ for the [block size](../definitions/grh_data_t.md) of $`D`$, with $`r`$ its rank. A pair includes the condition $`1\le z\le t`$.

1. For every real $`\ell`$, if $`t`$ has upper exponent $`\ell`$, then $`z`$ has upper exponent $`\ell`$.

## Proof

1. The upper endpoint of the pair condition gives $`z\le t`$. Apply [upper-bound transfer for natural numbers](grh_has_log_upper_of_le.md) to get $`|z|=z\le t=|t|\le e^\ell`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleLevelExponent.lean#L48-L48)

```lean
instance {l} [D.HasLogUpper D.t l] : D.HasLogUpper p.z l := D.hasLogUpper_of_le p.7.2
```
