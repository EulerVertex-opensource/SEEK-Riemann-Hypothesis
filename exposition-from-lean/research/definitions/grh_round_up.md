---
type: definition
title: "Rounding up to a natural multiple of the data modulus"
status: draft
depends_on: [grh_data_n1, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.roundUp"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "88-88"
  statement_hash: "c7476a477907"
  proof_hash: "a6b52b9b14dd"
uses_definitions: []
---

## Statement

For any [parameter record](grh_parameters_2.md) $`P`$, any [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and any $`y\in\mathbb R`$, let $`N_1=N_1(P,s)=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}2^s\in\mathbb N`$ be the [natural number](grh_data_n1.md) $`N_1`$ attached to $`D`$, where $`s`$ is the natural-number exponent stored in $`D`$ and the second factor is the [tower degree](grh_tower_deg.md) of $`s`$. We write $`N_1\lceil y/N_1\rceil`$ for the natural number

```math
N_1\left\lceil\frac{y}{N_1}\right\rceil_{\mathbb N}\in\mathbb N.
```

In the quotient, $`N_1`$ is viewed as a real number, with the convention that the quotient is $`0`$ if $`N_1=0`$. The natural ceiling $`\lceil t\rceil_{\mathbb N}`$ is the least natural number at least $`t`$, so the result is $`0`$ when $`y\le 0`$. For $`N_1>0`$, it is the least nonnegative integer multiple of $`N_1`$ at least $`y`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L88-L88)

```lean
/-- The number N₁⌈y/N₁⌉, or 0 if y ≤ 0: the least natural multiple of N₁ that is at least y. -/
def roundUp := D.N₁ * ⌈y / D.N₁⌉₊
```
