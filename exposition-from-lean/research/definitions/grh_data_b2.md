---
type: definition
title: "Rounding the quotient a/x₁ up to a multiple of N₁"
status: draft
depends_on: [grh_round_up, grh_data_a, grh_data_x1, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.b₂"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "109-109"
  statement_hash: "d04f129ef7e3"
  proof_hash: "42fd96f3cc8b"
uses_definitions: []
---

## Statement

For any [admissible parameter pair](grh_parameters_2.md) $`P`$ and [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`s`$ be the exponent of $`D`$ and $`N_1=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$. The modulus $`N_1`$ is positive. The parameter condition $`N_0\nmid d+1`$ together with $`N_0\mid 2(d+1)`$ rules out $`N_0=0`$, and the [tower degree](grh_tower_deg.md) $`3^{\lfloor\log_3s\rfloor+5}2^s`$ is a product of powers of $`2`$ and $`3`$.

Set $`x=\exp(\log x)`$, $`b=\exp(\log b)`$, and $`x_1=\exp(\log x_1)`$. For a real number $`t`$, write $`\lceil t\rceil_{\mathbb N}=\max(0,\lceil t\rceil)`$ for the natural-number ceiling. The natural number $`a`$ and the natural number $`b_2`$ are defined by
```math
a=N_1\left\lceil\frac{xb}{N_1}\right\rceil_{\mathbb N},
\qquad
b_2=N_1\left\lceil\frac{a}{x_1N_1}\right\rceil_{\mathbb N}.
```
We write $`b_2`$ for this rounded weight parameter. The quotients are real, with the natural numbers in them viewed as reals, and the outer multiplications are in $`\mathbb N`$. Thus $`b_2`$ is the least nonnegative integer multiple of $`N_1`$ that is at least $`a/x_1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L109-L109)

```lean
/-- The least multiple of N₁ that is at least a/x₁; the weight w₀⁻ (`Data.w` less h₂, at j = 0) at
places that are not thick. -/
def b₂ := D.roundUp (D.a / D.x₁)
```
