---
type: lemma
title: "Valuation criterion for multiplication by the inverse of a uniformizer"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_loc_field, grh_uniformizer_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "v_uniformizer_inv_mul_le_one_iff"
  module: "Lib.Adelic.Adeles.AdelicModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdelicModulus.lean"
  lines: "17-18"
---

## Statement

Let $`E`$ be a number field, $`w`$ a [finite place](../definitions/grh_fin_place.md) of $`E`$, and $`\varpi_w`$ the [chosen uniformizer](../definitions/grh_uniformizer_2.md) of the [completion](../definitions/grh_loc_field.md) $`E_w`$, with multiplicative $`\mathbb{Z}`$-valued valuation $`v`$ satisfying $`v(\varpi_w) = \exp(-1)`$. Then for every $`y \in E_w`$,

```math
v(\varpi_w^{-1} y) \le 1 \iff v(y) < 1.
```

## Proof

Since $`v(\varpi_w^{-1}) = \exp(1)`$, the inequality $`v(\varpi_w^{-1} y) \le 1`$ is equivalent to $`v(y) \le \exp(-1)`$, which in the discrete value group $`\mathbb{Z}^{m0}`$ (the ordered multiplicative copy of $`\mathbb{Z}`$ with an absorbing zero adjoined below every group element) is equivalent to $`v(y) < 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdelicModulus.lean#L17-L18)

```lean
lemma v_uniformizer_inv_mul_le_one_iff {y} : v ((uniformizer w).1⁻¹ * y) ≤ 1 ↔
  v y < 1 := by simp [← lt_mul_exp_iff_le]
```
