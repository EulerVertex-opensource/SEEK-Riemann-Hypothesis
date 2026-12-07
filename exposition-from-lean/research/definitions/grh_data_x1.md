---
type: definition
title: "The scale x₁ of admissible data"
status: draft
depends_on: [grh_data_2, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.x₁"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "55-55"
  statement_hash: "f83c155a4fbd"
  proof_hash: "806840ee5e5d"
uses_definitions: []
---

## Statement

For an [admissible datum](grh_data_2.md) $`D`$ over an [admissible parameter pair](grh_parameters_2.md) $`P`$, the scale $`x_1`$ of $`D`$ is the exponential of the stored logarithm $`\log x_1`$.

**Definition.** Let $`P`$ be an admissible parameter pair and let $`D`$ be an admissible datum over $`P`$. Here $`D`$ stores real numbers $`\log x`$, $`\log b`$, $`\log x_1`$, among other components. We write $`x_1`$ for the real number

```math
x_1 := \exp(\log x_1) = e^{\log x_1} \in \mathbb{R}.
```

The admissibility conditions on $`D`$ that involve $`\log x_1`$ (the scale conditions) are:

- $`10^{6}\log x \le \log x_1`$,
- $`10^{6}\log x_1 \le \log b`$,
- $`6\log\log x_1 \le \log\log b`$.

These are properties of $`D`$, not part of the definition of $`x_1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L55-L55)

```lean
abbrev x₁ := D.logX₁.exp
```
