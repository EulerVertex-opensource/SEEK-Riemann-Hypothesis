---
type: lemma
title: "A real with a logarithmic lower bound is positive"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_log_lower, grh_parameters_2, grh_data_2, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.HasLogBound.pos"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "43-43"
  statement_hash: "84c4512280d8"
  proof_hash: "86e284825bb5"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$, and $`F,\ell\in\mathbb{R}`$. Assume that $`F`$ has the [logarithmic lower bound](../definitions/grh_has_log_lower.md) $`\ell`$, that is, $`e^{\ell}\le F`$; this is the [logarithmic bound](../definitions/grh_has_log_bound.md) $`\ell`$ of type false. Then $`0< F`$.

## Proof

By definition, a logarithmic lower bound is a logarithmic bound of type false, and for type false the single requirement of a logarithmic bound is the lower inequality. So the hypothesis gives

```math
\exp(\ell)\le F.
```

For every real $`\ell`$, $`\exp(\ell)>0`$. Chaining,

```math
0<\exp(\ell)\le F,
```

so $`0< F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L43-L43)

```lean
lemma HasLogBound.pos [D.HasLogLower F l] : 0 < F := by grind
```
