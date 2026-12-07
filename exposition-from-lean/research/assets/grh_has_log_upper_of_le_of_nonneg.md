---
type: lemma
title: "An exponential upper bound passes to a smaller nonnegative real"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_log_upper, grh_parameters_2, grh_data_2, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasLogUpper_of_le_of_nonneg"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "96-97"
  statement_hash: "3b0d82195a46"
  proof_hash: "b427df2c0c02"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`F,G,\ell\in\mathbb R`$. Assume that $`F`$ has the [logarithmic upper bound](../definitions/grh_has_log_upper.md) $`\ell`$, meaning $`|F|\le \exp(\ell)`$. If $`G\le F`$ and $`0\le G`$, then $`G`$ has the logarithmic upper bound $`\ell`$, meaning $`|G|\le \exp(\ell)`$.

## Proof

From $`0\le G\le F`$ we get $`0\le F`$. Thus $`|G|=G`$ and $`|F|=F`$. By definition, a logarithmic upper bound is the [logarithmic bound](../definitions/grh_has_log_bound.md) of type true, so its requirement gives the assumed inequality $`|F|\le \exp(\ell)`$. Hence

```math
|G|=G\le F=|F|\le \exp(\ell).
```

This inequality is the requirement for $`G`$ to have the logarithmic upper bound $`\ell`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L96-L97)

```lean
lemma hasLogUpper_of_le_of_nonneg (e : G ≤ F) (h : 0 ≤ G := by positivity) :
  D.HasLogUpper G l := by grind
```
