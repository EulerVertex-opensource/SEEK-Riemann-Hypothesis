---
type: definition
title: "The scale b of admissible data"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_parameters_c]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.b"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "58-58"
  statement_hash: "3245a6f1b9e6"
  proof_hash: "c6e0fdb6bb16"
uses_definitions: []
---

## Statement

The scale $`b`$ of an admissible datum $`D`$ is the exponential of its stored logarithm $`\log b`$.

**Definition.** Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) and let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$, with real logarithms $`\log x`$, $`\log b`$, $`\log x_1`$, natural numbers $`s, m, r`$, and its other components. We write $`b`$ for the real number

```math
b := \exp(\log b) = e^{\log b} \in \mathbb{R}.
```

It depends only on $`D`$ (and on $`P`$). Since $`\exp`$ is positive, $`b > 0`$. By the scale conditions on $`D`$, $`\log\log b \ge 10^{12} c`$, where $`c`$ is the [parameter constant](grh_parameters_c.md) of $`P`$, so $`b`$ is in fact very large. The convention is that sizes are stored on the logarithmic scale, with $`b = e^{\log b}`$ recovered by exponentiation.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L58-L58)

```lean
abbrev b := D.logB.exp
```
