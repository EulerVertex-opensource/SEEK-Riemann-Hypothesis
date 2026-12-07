---
type: definition
title: "Logarithmic lower bound predicate"
status: draft
depends_on: [grh_has_log_bound, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.HasLogLower"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "41-41"
  statement_hash: "406cb3eb5c82"
  proof_hash: "e471ab2ed9ea"
uses_definitions: []
---

## Statement

For real numbers $`F`$ and $`\ell`$, we say that $`F`$ has a logarithmic lower bound $`\ell`$, written $`e^{\ell}\le F`$, if this lower bound holds.

Scope and conventions: $`P`$ is a [parameter record](grh_parameters_2.md) and $`D`$ is fixed [admissible data](grh_data_2.md) for $`P`$. The auxiliary notion is the [logarithmic bound of type](grh_has_log_bound.md) $`u`$, where $`u`$ is a Boolean value and $`F,\ell`$ are real numbers. Its single requirement is $`|F|\le e^{\ell}`$ if $`u`$ is true and $`e^{\ell}\le F`$ if $`u`$ is false.

Definition. A logarithmic lower bound is a logarithmic bound of type false. For real $`F,\ell`$, it is the property whose single requirement is

```math
\exp(\ell)\le F.
```

The type true would instead give $`|F|\le\exp(\ell)`$. The requirement does not mention $`D`$, so $`D`$ enters only as a parameter.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L41-L41)

```lean
abbrev HasLogLower := D.HasLogBound false
```
