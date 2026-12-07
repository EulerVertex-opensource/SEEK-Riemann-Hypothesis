---
type: lemma
title: "Closed-interval bounds for the nominal weight"
status: draft
source:
  kind: note
depends_on: [grh_le_of_has_log_bound]
uses_definitions: [grh_nominal_weight, grh_data_a, grh_data_x1, grh_data_x_2, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.nominalWeight_mem_Icc"
  module: "New.Data.Weights"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Weights.lean"
  lines: "14-16"
  statement_hash: "6d2b8c8c7a4d"
  proof_hash: "1ad8e604c3cf"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, and every infinite place $`\sigma\in\Phi`$ of the [cyclotomic field](../definitions/grh_data_e.md) $`E`$ of $`D`$, let $`x=\exp(\log x)`$ be the [scale](../definitions/grh_data_x_2.md) $`x`$, let $`x_1=\exp(\log x_1)`$ be the [scale](../definitions/grh_data_x1.md) $`x_1`$, and let the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$ be viewed as a real number. The [nominal weight](../definitions/grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ if $`\sigma\in \mathrm{Thick}`$ and $`a/x_1`$ otherwise. Then

```math
w^{\mathrm{nom}}(\sigma)\in [a/x_1,\,a/x].
```

## Proof

Write $`L=\log x`$ and $`L_1=\log x_1`$, and let $`s`$ be the tower exponent of $`D`$. The power condition on $`m`$ in the definition of admissible data supplies a natural number $`e`$ with $`s=22(e+1)`$, so $`s\ge 22`$. By the bound $`s\le32\log x`$, the real value of $`s`$ is at most $`32L`$. Hence $`L\ge 22/32>0`$. The scale inequalities of $`D`$ give $`10^6L\le L_1`$, and therefore $`L\le L_1`$. Positivity and monotonicity of the real exponential give $`0< x\le x_1`$.

Since $`a`$ is a natural number, $`a\ge 0`$. Thus $`a(x_1-x)\ge 0`$, and

```math
\frac{a}{x}-\frac{a}{x_1}=\frac{a(x_1-x)}{xx_1}\ge 0,
```

because $`xx_1>0`$. The endpoints are therefore ordered. By the definition of the nominal weight, a thick place has weight equal to the upper endpoint, and every other place has weight equal to the lower endpoint. Both endpoints belong to the closed interval.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Weights.lean#L14-L16)

```lean
lemma nominalWeight_mem_Icc :
  D.nominalWeight σ ∈ Icc (D.a / D.x₁) (D.a / D.x) := by
  simp [mem_Icc]; split <;> simp_all <;> use D.le_of_hasLogBound
```
