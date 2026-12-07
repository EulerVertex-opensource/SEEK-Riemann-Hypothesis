---
type: lemma
title: "Transfer of a logarithmic upper bound"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_log_upper, grh_parameters_2, grh_data_2, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasLogUpper_of_abs_le"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "94-94"
  statement_hash: "dae2c9bb716e"
  proof_hash: "1e0ffe9f7b93"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`F,G,\ell\in\mathbb R`$. Assume that $`F`$ has the [logarithmic upper bound](../definitions/grh_has_log_upper.md) $`\ell`$, meaning $`|F|\le \exp(\ell)`$. If $`|G|\le F`$, then $`G`$ has the logarithmic upper bound $`\ell`$, meaning $`|G|\le \exp(\ell)`$.

## Proof

By definition, a logarithmic upper bound is the [logarithmic bound](../definitions/grh_has_log_bound.md) of type true. The requirement of the assumed bound therefore gives $`|F|\le \exp(\ell)`$. Since $`F\le |F|`$, transitivity gives

```math
|G|\le F\le |F|\le \exp(\ell).
```

The resulting inequality is the requirement for $`G`$ to have the logarithmic upper bound $`\ell`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L94-L94)

```lean
lemma hasLogUpper_of_abs_le : |G| ≤ F → D.HasLogUpper G l := by grind
```
