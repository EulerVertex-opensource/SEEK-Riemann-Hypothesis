---
type: definition
title: "Height per row"
status: draft
depends_on: [grh_tops, grh_data_a, grh_data_k, grh_dir_cost, grh_data_n_2, grh_jet_size, grh_data_prime_sum, grh_parameters_place_class]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.heightPerRow"
  module: "New.Columns.SizeEstimates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/SizeEstimates.lean"
  lines: "20-21"
  statement_hash: "39bb1d551c77"
  proof_hash: "235440edf3da"
uses_definitions: []
---

## Statement

For any parameter $`P`$ and datum $`D\in\mathrm{Data}(P)`$, we write $`h_0`$ for the height per row, the real number
```math
h_0
:=m\left(\sum_{\tau\in \mathrm{Tops}}
\left[\mathrm{jet}(a)-\mathrm{Ask}_\tau(a)\right]+k\,\mathrm{cost}_{\mathrm{dir}}\right)
-|\mathrm{Tops}|\,a\,\log N.
```
Here $`\mathrm{Tops}`$ is the finite set of [infinite places with trivial class modulo](grh_tops.md) $`N_0`$: the subset of the set $`\Phi=V_E^\infty`$ of infinite places of the field $`E`$ attached to $`D`$ consisting of those $`\tau`$ whose [class](grh_parameters_place_class.md) $`\mathrm{cyc}_{N_0}(\tau)`$ modulo $`N_0`$ is $`1`$, for the divisor $`N_0`$ of the cyclotomic order $`N_1`$ attached to $`D`$. The number $`|\mathrm{Tops}|`$ denotes its cardinality. The quantities on the right are attached to $`D`$: $`m`$ is the number of theta lifts, $`a`$ [↗](grh_data_a.md) the rounded weight scale, $`k`$ [↗](grh_data_k.md) the column rank, $`\mathrm{jet}`$ the [jet size](grh_jet_size.md), $`\mathrm{Ask}_\tau`$ the [weighted prime sum](grh_data_prime_sum.md) at $`\tau`$, and $`\mathrm{cost}_{\mathrm{dir}}`$ the [directional cost](grh_dir_cost.md). In particular, the place argument of the weighted prime sum is $`\tau`$, and its first argument is $`a`$ viewed as a real number. Natural-number quantities in the displayed real arithmetic are viewed as real numbers. The term $`k\,\mathrm{cost}_{\mathrm{dir}}`$ occurs once outside the sum, so its contribution to $`h_0`$ is $`m k\,\mathrm{cost}_{\mathrm{dir}}`$. The logarithm is the real logarithm with the convention $`\log 0=0`$ and $`\log t=\log|t|`$ for $`t\ne0`$. The symbol $`N`$ denotes the [chosen prime level](grh_data_n_2.md) of $`D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/SizeEstimates.lean#L20-L21)

```lean
noncomputable def heightPerRow := D.m * (∑ τ ∈ D.tops,
  (D.jetSize D.a - D.primeSum D.a τ) + D.k * D.dirCost) - #D.tops * D.a * .log D.N
```
