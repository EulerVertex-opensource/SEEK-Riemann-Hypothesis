---
type: definition
title: "The natural number t = 5r attached to admissible data"
status: draft
depends_on: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.t"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "85-85"
  statement_hash: "140b87fdd79d"
  proof_hash: "faa74bda3ba9"
uses_definitions: []
---

## Statement

For an [admissible parameter pair](grh_parameters_2.md) $`P`$ and an [admissible datum](grh_data_2.md) $`D`$ over $`P`$, the natural number $`t`$ attached to $`D`$ is five times the row rank $`r`$ of $`D`$.

**Definition.** Let $`P`$ be an admissible parameter pair and let $`D`$ be an admissible datum over $`P`$, with row rank $`r \in \mathbb{N}`$. We write $`t`$ for the natural number

```math
t := 5r .
```

The product is in $`\mathbb{N}`$.

Conditions on $`r`$ from the definition of admissible data: $`r \in \mathbb{N}`$ satisfies $`r \in [\exp(5\log x),\, 3\exp(5\log x)]`$ as a real inequality, where $`\log x`$ is the stored logarithm of the scale $`x`$. There is also some $`e \in \mathbb{N}`$ with $`r = 3^{e+1}`$. These constraints are part of the datum $`D`$. They are not part of the definition of $`t`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L85-L85)

```lean
def t := 5 * D.r
```
