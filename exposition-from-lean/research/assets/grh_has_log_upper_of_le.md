---
type: lemma
title: "Monotonicity of the logarithmic upper bound for natural numbers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_log_upper, grh_parameters_2, grh_data_2, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasLogUpper_of_le"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "111-111"
  statement_hash: "baf28e76f95c"
  proof_hash: "cae3b083407f"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, let $`\ell`$ be a real number, and let $`A,B`$ be natural numbers. Suppose that $`A`$, viewed as a real number, has the [logarithmic upper bound](../definitions/grh_has_log_upper.md) $`\ell`$, that is, $`|A|\le \exp(\ell)`$. If $`B\le A`$ in $`\mathbb N`$, then $`B`$, viewed as a real number, has the logarithmic upper bound $`\ell`$, that is, $`|B|\le \exp(\ell)`$.

## Proof

By definition, a logarithmic upper bound is the [logarithmic bound](../definitions/grh_has_log_bound.md) of type true, whose single requirement for a real number $`F`$ is $`|F|\le \exp(\ell)`$. So the hypothesis is $`|A|\le \exp(\ell)`$, and the goal is $`|B|\le\exp(\ell)`$. Step 1: the inclusion $`\mathbb N\subset\mathbb R`$ is monotone, so $`B\le A`$ in $`\mathbb N`$ gives $`B\le A`$ in $`\mathbb R`$. Step 2: both numbers are nonnegative, so $`|B|=B`$ and $`|A|=A`$. Step 3: chain $`|B|=B\le A=|A|\le \exp(\ell)`$, using the hypothesis in the last step. This is the requirement for $`B`$ to have the logarithmic upper bound $`\ell`$, with the same $`\ell`$ as in the hypothesis.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L111-L111)

```lean
lemma hasLogUpper_of_le : B ≤ A → D.HasLogUpper B l := by grind [cast_le]
```
