---
type: lemma
title: "Valuation of the chosen level at a finite place above it"
status: draft
source:
  kind: note
depends_on: [grh_int_valuation_p, grh_not_dvd_n1_mul_d_of_mod_eq_one, grh_n_mod_eq_one]
uses_definitions: [grh_data_n_2, grh_parameters_2, grh_data_2, grh_cyclo_conductor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.v_N_eq_exp_neg_one"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "26-28"
  statement_hash: "564a8d38ddee"
  proof_hash: "147a0b5026c8"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$ with exponent $`s`$, and let $`w`$ be a finite place of the field $`E=E(P,s)`$ of $`D`$. Write $`N\in\mathbb N`$ for the [chosen prime level](../definitions/grh_data_n_2.md), $`\mathfrak p_w\subset\mathcal O_E`$ for the nonzero prime ideal corresponding to $`w`$, and $`v_w`$ for the multiplicative valuation on the completion $`E_w`$. If the image of $`N`$ in $`\mathcal O_E`$ lies in $`\mathfrak p_w`$, then

```math
v_w(N)=\mathrm{exp}(-1),
```

where the argument of $`v_w`$ is the image of $`N`$ in $`E_w`$ and $`\mathrm{exp}`$ is the map from additive integers into the nonzero part of the multiplicative value group with zero.

## Proof

The level $`N`$ is prime. By [the congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md) and the definition of the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md) $`N_1d`$, we have $`N\equiv 1\pmod{N_1(P,s)\,d}`$. Applying [the non-divisibility](grh_not_dvd_n1_mul_d_of_mod_eq_one.md) of $`N_1(s)d`$ by a prime congruent to one modulo it with this congruence and the primality of $`N`$ gives $`N\nmid N_1(P,s)\,d`$.

Let $`x`$ be the image of $`N`$ in $`\mathcal O_E`$. Because $`E=E(P,s)`$, [the valuation of a prime away from the level and quadratic parameter](grh_int_valuation_p.md) applies at the finite place $`w`$ with $`p=N`$. Its hypotheses are the primality and nondivisibility just established and the assumed membership $`x\in\mathfrak p_w`$. It follows that $`\lvert x\rvert_w=\mathrm{exp}(-1)`$, where $`\lvert\cdot\rvert_w`$ is the $`w`$-adic valuation on $`\mathcal O_E`$ in multiplicative form.

By the description of the completion valuation on algebraic integers, the valuation on $`E_w`$ of the image of $`x`$ under $`\mathcal O_E\to E\to E_w`$ is $`\lvert x\rvert_w`$. Both maps preserve natural-number casts, so that image is the element $`N`$ of $`E_w`$. Substituting the computed integral valuation gives the claimed equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L26-L28)

```lean
lemma v_N_eq_exp_neg_one (h : ↑D.N ∈ w.1) : Valued.v (D.N : LocField w) = .exp (-1) := by
  simp [← Parameters.intValuation_p h (Parameters.not_dvd_N₁_mul_d_of_modEq_one D.N_modEq_one),
    ← v_algebraMap_eq_intValuation]
```
