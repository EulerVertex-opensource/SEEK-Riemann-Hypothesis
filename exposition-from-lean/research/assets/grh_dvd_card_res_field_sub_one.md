---
type: lemma
title: "Divisibility and a size bound for residue fields at chosen places"
status: draft
source:
  kind: note
depends_on: [grh_nat_lt_of_has_log_bound, grh_q_eq_g, grh_has_log_bound_chosen_place_levels, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_card_res_field]
uses_definitions: [grh_data_chosen, grh_parameters_m_omega, grh_parameters_2, grh_data_2, grh_chosen_place, grh_formalization_conventions, grh_chosen_level, grh_data_e, grh_fin_place, grh_parameters_e, grh_res_field, grh_fin_place_q]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.dvd_card_resField_sub_one"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "155-158"
  statement_hash: "ae4b815911fd"
  proof_hash: "1a9e894cba72"
---

## Statement

Let $`P`$ be admissible parameters and let $`D`$ be admissible data for these parameters. Write $`s=s_D`$, $`E=E_D`$, and $`M=M_\omega(s)=(N_0d_P)^{s+6}`$. For every pair $`x=(i,w)`$ with $`i\in\{0,1\}`$ and $`w\in \mathcal P^{D}(i)`$, let $`q`$ be the cardinality of the residue field of the completion $`E_w`$. Here $`\mathcal P^{D}(i)`$ consists of the finite places $`w`$ whose prime ideal in $`\mathcal O_E`$ contains both the image of $`\mathbf g_D(i)`$ and the complex conjugate of the image of $`\pi_G`$. Then

```math
3^2\mid(q\mathbin{\dot{-}}1),\qquad M^2\mid(q\mathbin{\dot{-}}1),\qquad M+1<q,
```

where divisibility is in $`\mathbb N`$ and $`q\mathbin{\dot{-}}1=\max\{q-1,0\}`$ is natural-number subtraction.

## Proof

Fix $`x=(i,w)`$ with $`i\in\{0,1\}`$ and
$`w\in\mathcal P^D(i)`$. Let $`k_w`$ be the residue field of the completion $`E_w`$
([Residue field at a finite place of a number field](../definitions/grh_res_field.md)),
and let $`\mathfrak p_w`$ be the corresponding nonzero prime ideal of
$`\mathcal O_E`$ ([Definition A.97](../definitions/grh_fin_place.md)).
By [Definitions A.351](../definitions/grh_data_e.md) and [A.367](../definitions/grh_parameters_e.md),
$`E=E_D`$ is the cyclotomic extension of $`K_P`$ specified by $`D`$ and is a number field.
By [Cardinality of the residue field at a finite place](grh_card_res_field.md),
we have $`q=\#k_w=q_w`$, where $`q_w=\#(\mathcal O_E/\mathfrak p_w)`$ is the
absolute norm of $`\mathfrak p_w`$ ([Definition A.106](../definitions/grh_fin_place_q.md)).
The condition on tagged places in [Definition A.385](../definitions/grh_chosen_level.md)
gives that the image of $`\mathbf g_D(i)`$ belongs to $`\mathfrak p_w`$.
Applying [Absolute norm of a finite place above a designated prime](grh_q_eq_g.md)
gives $`q_w=\mathbf g_D(i)`$. The divisibility condition on the level primes
in [Definition A.373](../definitions/grh_data_2.md) then gives
$`M^2\mid(q\mathbin{\dot{-}}1)`$ in $`\mathbb N`$.

Admissibility gives $`18480\mid N_0`$ ([Definition A.363](../definitions/grh_parameters_2.md)).
Since $`18480=3\cdot6160`$, we have $`3\mid N_0d_P`$. The exponent $`s+6`$ is
positive, so $`N_0d_P\mid (N_0d_P)^{s+6}=M`$
([The residue-character order parameter](../definitions/grh_parameters_m_omega.md)).
Thus $`3\mid M`$, and squaring gives $`3^2\mid M^2`$. By transitivity,
$`3^2\mid(q\mathbin{\dot{-}}1)`$.

For the strict inequality, $`q=\mathbf g_D(i)`$ is prime
([Definition A.373](../definitions/grh_data_2.md)), so
$`q\mathbin{\dot{-}}1=q-1>0`$. Also $`M\ne0`$
([The residue-character order parameter](../definitions/grh_parameters_m_omega.md)),
and $`3\mid M`$ gives $`M\ge3`$. Since $`M^2\mid(q-1)`$, write $`q-1=kM^2`$
with $`k\in\mathbb N`$. Positivity of $`q-1`$ gives $`k\ge1`$. Hence

```math
q-1\ge M^2>M.
```

Adding $`1`$ gives $`M+1<q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L155-L158)

```lean
lemma Data.dvd_card_resField_sub_one x : let q := .card (ResField (D.chosen x)); 3 ^ 2 ∣ q - 1 ∧
    P.Mω D.s ^ 2 ∣ q - 1 ∧ P.Mω D.s + 1 < q := (card_ResField _).trans (D.q_eq_g x.2.2.2) ▸
  ⟨by grw [← dvd_g_sub_one, Parameters.Mω, ← P.3, pow_add]; lia, D.dvd_g_sub_one _,
  D.nat_lt_of_hasLogBound⟩
```
