---
type: lemma
title: "The rank sum is at most the half-gap"
status: draft
source:
  kind: note
depends_on: [grh_nat_le_of_has_log_bound]
uses_definitions: [grh_data_k, grh_data_t, grh_data_h2, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.k_add_t_add_one_le_h₂"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "210-210"
  statement_hash: "1080f99e95c0"
  proof_hash: "4009b5863b48"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`r`$ be the row rank and $`m`$ the number of theta lifts of $`D`$. Define the natural numbers $`k=\max\{r+1-m,0\}`$, with subtraction truncated at zero, $`t=5r`$, and $`h_2=r^8`$. Then

```math
k+t+1\le h_2.
```

## Proof

By the definition of admissible data, there is a natural number $`e`$ such that $`r=3^{e+1}=3\cdot 3^e`$. Since $`3^e\ge 1`$, we have $`r\ge 3`$. By the definition of the [rank](../definitions/grh_data_k.md) $`k`$, $`k`$ is obtained by subtracting the natural number $`m`$ from $`r+1`$ with truncation at zero, so $`k\le r+1`$. Substituting the definition $`t=5r`$ [↗](../definitions/grh_data_t.md) gives

```math
k+t+1\le (r+1)+5r+1=6r+2\le 8r,
```

where the last inequality uses $`2\le 2r`$. Also, $`r^7=r^2r^5\ge r^2\ge 9`$ because $`r\ge 3`$. Multiplying $`8\le r^7`$ by $`r`$ yields $`8r\le r^8=h_2`$, by the definition of $`h_2`$ [↗](../definitions/grh_data_h2.md). Combining these inequalities proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L210-L210)

```lean
/-- The number k + t + 1 is at most the half-gap h₂ = r⁸. -/
lemma k_add_t_add_one_le_h₂ : D.k + D.t + 1 ≤ D.h₂ := D.nat_le_of_hasLogBound
```
