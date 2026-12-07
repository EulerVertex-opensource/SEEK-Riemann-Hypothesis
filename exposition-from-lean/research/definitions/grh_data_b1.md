---
type: definition
title: "The parameter b₁: rounding the quotient a/x up to a multiple of N₁"
status: draft
depends_on: [grh_round_up, grh_data_a, grh_data_x_2, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.b₁"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "105-105"
  statement_hash: "e6abd59ddc6c"
  proof_hash: "190237a1c59c"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) (natural numbers $`N_0`$, $`d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, $`N_0\nmid d+1`$). Let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$, with real logarithms $`\log x`$, $`\log b`$, $`\log x_1`$, natural numbers $`s`$, $`m`$, $`r`$, and the remaining components (the thick places, $`g`$, $`\pi_G`$ and the admissibility conditions). Define $`x=\exp(\log x)`$, $`b=\exp(\log b)`$, and $`N_1=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md). [Rounding up](grh_round_up.md) sends a real number $`y`$ to $`N_1\lceil y/N_1\rceil`$, using the natural-number ceiling, so the value is $`0`$ if $`y\le 0`$. Let $`a=N_1\lceil xb/N_1\rceil`$ be the [natural number](grh_data_a.md) $`a`$ of $`D`$. We write $`b_1`$ for the natural number

```math
b_1=N_1\left\lceil\frac{a/x}{N_1}\right\rceil,
```

where $`a`$ is viewed as a real number and the divisions are real divisions. When $`N_1>0`$, $`b_1`$ is the least natural multiple of $`N_1`$ that is at least $`a/x`$. The formula uses only $`s`$, $`\log x`$ and $`\log b`$, through $`x`$, $`b`$, $`a`$ and $`N_1`$. The other components and the admissibility conditions do not appear in it. At each thick place $`\sigma`$, the [weight](grh_data_w.md) at index zero equals $`b_1+h_2`$, where $`h_2`$ is the [half-gap](grh_data_h2.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L105-L105)

```lean
/-- The least multiple of N₁ that is at least a/x; it is the weight w₀⁻ (`Data.w` less h₂, at j = 0)
at thick places. -/
def b₁ := D.roundUp (D.a / D.x)
```
