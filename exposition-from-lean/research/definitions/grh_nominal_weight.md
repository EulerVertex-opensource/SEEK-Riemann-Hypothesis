---
type: definition
title: "Nominal weight of an infinite place"
status: draft
depends_on: [grh_data_phi, grh_data_a, grh_data_x_2, grh_data_x1, grh_parameters_2, grh_data_2, grh_data_n1, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nominalWeight"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "134-134"
  statement_hash: "d0a4d14c0e35"
  proof_hash: "4936609fc009"
uses_definitions: []
---

## Statement

For each [admissible parameter pair](grh_parameters_2.md) $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`s\in\mathbb N`$ be the exponent of $`D`$ and $`N_1`$ its [cyclotomic order](grh_data_n1.md). Let $`E`$ be the [cyclotomic field](grh_data_e.md) of order $`N_1`$ over $`K=\mathbb Q(i\sqrt d)`$. Write $`\Phi`$ for the [set of infinite places](grh_data_phi.md) of $`E`$ and $`\mathrm{Thick}\subseteq\Phi`$ for the finite set of thick places of $`D`$. The scales are $`x=\exp(\log x)`$, $`x_1=\exp(\log x_1)`$, and $`b=\exp(\log b)`$. The [natural number](grh_data_a.md) $`a`$ is defined by

```math
a=N_1\left\lceil\frac{xb}{N_1}\right\rceil_+,
```

where $`\lceil t\rceil_+=\max\{0,\lceil t\rceil\}`$ is regarded as a natural number. Inside the ceiling, $`N_1`$ is viewed as a real number and division is totalized by $`u/0=0`$. We write $`w^{\mathrm{nom}}\colon\Phi\to\mathbb R`$ for the nominal weight, given by

```math
w^{\mathrm{nom}}(\sigma)=\begin{cases}
a/x & \text{if }\sigma\in \mathrm{Thick},\\
a/x_1 & \text{if }\sigma\notin \mathrm{Thick},
\end{cases}
```

with $`a`$ viewed as a real number. Both denominators in the weight formula are positive because they are real exponentials.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L134-L134)

```lean
/-- The real weight w(σ), equal to a/x if the infinite place σ is thick and to a/x₁ otherwise. -/
def nominalWeight (σ : D.Φ) := D.a / ite (σ ∈ D.thick) D.x D.x₁
```
