---
type: definition
title: "Congruence budget"
status: draft
depends_on: [grh_budget, grh_data_k, grh_data_2, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.B₀"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "250-250"
  statement_hash: "ebcea2a82512"
  proof_hash: "938063f68f70"
uses_definitions: []
---

## Statement

For every parameter record $`P`$ and every [admissible data record](grh_data_2.md) $`D`$ for $`P`$, we write $`B_0`$ for the real-valued congruence budget, with $`D`$ implicit:

```math
B_0=\frac{fa(\log b)^3}{mk}.
```

Here the numerator is the [error budget](grh_budget.md) of $`D`$, $`m`$ and $`r`$ are natural-number parameters of $`D`$, and $`k=\max\{r+1-m,0\}`$ is [the rank](grh_data_k.md) $`k`$, computed by truncated natural-number subtraction. The natural number $`f`$ counts the infinite places of the CM field $`E`$ of $`D`$. For the data scales $`x`$ and $`b`$, the natural number $`a=N_1\lceil xb/N_1\rceil`$ is the [round-up](grh_round_up.md) of $`xb`$. The quantity $`\log b`$ is the stored real logarithmic scale for $`b`$. The natural-number factors $`f`$, $`a`$, $`m`$, and $`k`$ are cast to $`\mathbb R`$ in the quotient. Real division is totalized, so the formula gives $`B_0=0`$ if $`mk=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L250-L250)

```lean
/-- The budget for congruences B₀ = f·a·(log b)³/(mk), a = `Data.a`. -/
noncomputable abbrev Data.B₀ := D.budget / (D.m * D.k)
```
