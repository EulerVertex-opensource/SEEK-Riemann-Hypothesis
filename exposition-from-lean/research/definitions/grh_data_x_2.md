---
type: definition
title: "The real parameter x of an admissible datum, defined as exp(log x)"
status: draft
depends_on: [grh_data_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.x"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "52-52"
  statement_hash: "b7ab55e3cb0c"
  proof_hash: "e7127e9b78dd"
uses_definitions: []
---

## Statement

For an [admissible datum](grh_data_2.md) $`D`$ over an admissible parameter pair $`P`$, the scale $`x`$ of $`D`$ is the real number obtained by exponentiating the stored logarithm $`\log x`$ of $`D`$.

**Definition.** We write $`x`$ for the real number

```math
x := \exp\big(\log x\big),
```

where $`\log x\in\mathbb{R}`$ and $`\exp\colon\mathbb{R}\to\mathbb{R}`$ is the real exponential, so $`x\in\mathbb{R}`$ and $`x>0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L52-L52)

```lean
abbrev x := D.logX.exp
```
