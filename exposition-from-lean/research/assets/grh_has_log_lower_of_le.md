---
type: lemma
title: "Logarithmic lower bounds are preserved under increasing the quantity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_log_lower, grh_parameters_2, grh_data_2, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasLogLower_of_le"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "113-113"
  statement_hash: "6dd326dd0a0d"
  proof_hash: "5d9e2b19fa32"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`F,G,\ell'\in\mathbb R`$. Assume that $`G`$ has the [logarithmic lower bound](../definitions/grh_has_log_lower.md) $`\ell'`$, that is, $`\exp(\ell')\le G`$. If $`G\le F`$, then $`F`$ has the logarithmic lower bound $`\ell'`$, that is, $`\exp(\ell')\le F`$.

## Proof

By definition, the logarithmic lower bound $`e^{\ell'}\le G`$ is the [logarithmic bound](../definitions/grh_has_log_bound.md) $`\ell'`$ of type false for $`G`$. Its single requirement is the inequality $`\exp(\ell')\le G`$, since for type false the lower-bound case is selected. Given $`G\le F`$, transitivity of the real order gives

```math
\exp(\ell')\le G\le F.
```

Thus $`\exp(\ell')\le F`$, which is the requirement of the logarithmic bound $`\ell'`$ of type false for $`F`$, and hence $`F`$ has the logarithmic lower bound $`\ell'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L113-L113)

```lean
lemma hasLogLower_of_le : G ≤ F → D.HasLogLower F l' := by grind
```
