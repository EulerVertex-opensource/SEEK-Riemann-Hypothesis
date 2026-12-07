---
type: lemma
title: "Norm on a local completion as an integer power of the residue-field cardinality"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_loc_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "norm_locField_eq_q_zpow"
  module: "Lib.Adelic.Adeles.AdelicModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdelicModulus.lean"
  lines: "20-21"
---

## Statement

Let $`E`$ be a number field, $`w`$ a [finite place](../definitions/grh_fin_place.md) of $`E`$ with residue-field order $`q_w = N(w)`$, and $`x \in E_w`$ a nonzero element of the [completion](../definitions/grh_loc_field.md) $`E_w`$. Then the normalized local norm of $`x`$ satisfies

```math
\|x\| = q_w^{\log v(x)},
```

where $`\log v(x) \in \mathbb{Z}`$ is the integer corresponding to the nonzero value $`v(x)`$ of the multiplicative $`w`$-adic valuation. Its target $`\mathbb{Z}^{m0}`$ is the ordered multiplicative copy of $`\mathbb{Z}`$ with an absorbing zero adjoined below every group element.

## Proof

By definition of the norm at a finite place, the norm of a nonzero element $`x \in E_w`$ is $`q_w`$ raised to the additive valuation exponent of $`v(x)`$, which equals $`\log v(x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdelicModulus.lean#L20-L21)

```lean
lemma norm_locField_eq_q_zpow {x : LocField w} : x ≠ 0 → ‖x‖ = w.q ^ (v x).log := by
  simp_all [FinitePlace.norm_def, WithZeroMulInt.toNNReal, toAdd_unzero_eq_log]
```
