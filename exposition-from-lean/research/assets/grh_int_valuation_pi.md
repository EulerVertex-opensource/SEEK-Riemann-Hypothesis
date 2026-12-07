---
type: lemma
title: "Valuation of the chosen level element at a finite place containing it"
status: draft
source:
  kind: note
depends_on: [grh_int_valuation_eq_of_mul_star, grh_n_mod_eq_one, grh_pi_mul_star]
uses_definitions: [grh_data_pi, grh_parameters_2, grh_data_2, grh_data_n_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.intValuation_pi"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "30-32"
  statement_hash: "71dd4cc6dfab"
  proof_hash: "54385a62e84c"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) over $`P`$, with exponent $`s`$. Write $`E=E(P,s)`$ for the field of $`D`$ and $`\pi\in\mathcal O_E`$ for the [chosen algebraic integer](../definitions/grh_data_pi.md) whose product with its conjugate is the level. For every finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its associated nonzero prime ideal of $`\mathcal O_E`$. If $`\pi\in\mathfrak p_w`$, then

```math
\lvert\pi\rvert_w=\exp(-1).
```

Here $`\lvert\cdot\rvert_w`$ is the $`w`$-adic valuation on $`\mathcal O_E`$ in multiplicative form, with values in the multiplicative copy of $`\mathbb Z`$ with an absorbing zero adjoined. The map $`\exp`$ sends an integer to the element with that exponent.

## Proof

Let $`N`$ be the [chosen prime level](../definitions/grh_data_n_2.md) of $`D`$. It is prime, and by [the congruence of the chosen level modulo the cyclotomic conductor](grh_n_mod_eq_one.md), $`N\equiv 1\pmod{N_1(P,s)\,d}`$. By [the norm equation for the chosen algebraic integer](grh_pi_mul_star.md), the equality $`\pi\overline\pi=N`$ holds in $`\mathcal O_E`$, where the bar denotes CM conjugation and $`N`$ is viewed in $`\mathcal O_E`$. Since $`\pi\in\mathfrak p_w`$ and $`\mathfrak p_w`$ is an ideal, multiplying by $`\overline\pi`$ shows that $`N\in\mathfrak p_w`$.

Apply [the valuation of an algebraic integer whose product with its conjugate is a prime times a coprime factor](grh_int_valuation_eq_of_mul_star.md) at exponent $`s`$, with the rational prime $`p=N`$ and the algebraic integer $`a=\pi`$. Its coprime-factor hypothesis asks for a natural number $`c`$ such that $`a\overline a=pc`$ in $`\mathcal O_E`$ and $`p`$ is coprime to $`c`$. Take $`c=1`$. The equality is $`\pi\overline\pi=N\cdot 1`$, and $`\gcd(N,1)=1`$. The prime, congruence, and ideal-membership hypotheses have all been verified, so the lemma gives the stated valuation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L30-L32)

```lean
lemma intValuation_pi (h : D.π ∈ w.1) : w.intValuation D.π = .exp (-1) :=
  Parameters.intValuation_eq_of_mul_star D.N_modEq_one
  (D.π_mul_star ▸ w.1.mul_mem_right _ h) ⟨1, by simp [π_mul_star]⟩ h
```
