---
type: lemma
title: "Small nonzero powers of residue characters detect the chosen places"
status: draft
source:
  kind: note
depends_on: [grh_order_of_omega, grh_nat_lt_of_has_log_bound, grh_n1_mul_d_dvd_m_omega, grh_omega_eq_one_of_not_is_chosen]
uses_definitions: [grh_data_omega, grh_is_chosen, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.omega_zpow_ne_one"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "86-90"
  statement_hash: "5a55606df255"
  proof_hash: "7d542e40faf1"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for the field of $`D`$ and $`m`$ for its natural number $`m`$. For each finite place $`w`$ of $`E`$, let $`\omega_w`$ be the prescribed complex-valued multiplicative [residue character](../definitions/grh_data_omega.md) of the residue field at $`w`$. The trivial character $`1`$ takes value $`1`$ on the nonzero residue classes and value $`0`$ at zero.

Let $`n\in\mathbb Z`$ satisfy $`0<|n|\le 8m`$. Then for every finite place $`w`$ of $`E`$,

```math
\omega_w^{\,n}\ne 1\quad\Longleftrightarrow\quad w\text{ is chosen}.
```

Here the power is taken in the character group, and $`w`$ is [chosen](../definitions/grh_is_chosen.md) when the prime ideal corresponding to $`w`$ contains the complex conjugate of the image of $`\pi_G`$ in $`\mathcal O_E`$.

## Proof

Write $`s`$ for the exponent of $`D`$, $`N_1=N_1(P,s)`$, and $`M=M_\omega(s)`$ for the residue-character order parameter. The size estimate $`8m< N_1d`$ follows directly from the requirements on $`D`$, which supply $`e\in\mathbb N`$ with $`m=2^{e+1}`$ and $`s=22(e+1)`$. Since $`e+4<22(e+1)`$, we have

```math
8m=2^{e+4}<2^s\le N_1d.
```

The last inequality follows from $`N_1=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}\cdot 2^s`$. The factor $`N_0`$ is positive, the power of $`3`$ is positive, and $`d`$ is prime and hence positive. Thus $`0<|n|< N_1d`$. A positive integer strictly smaller than $`N_1d`$ cannot be a multiple of $`N_1d`$. Since [the divisibility](grh_n1_mul_d_dvd_m_omega.md) $`N_1d\mid M_\omega`$ gives $`N_1d\mid M`$, it follows that $`M\nmid |n|`$.

Now fix a finite place $`w`$. If $`w`$ is chosen, [the exact order of the residue character at a chosen place](grh_order_of_omega.md) gives $`\mathrm{ord}(\omega_w)=M`$. Hence the equality $`\omega_w^n=1`$ would imply that $`M`$ divides $`n`$ in $`\mathbb Z`$, which is equivalent to $`M\mid |n|`$ in $`\mathbb N`$ and was ruled out above. Thus $`\omega_w^n\ne 1`$ at a chosen place. If $`w`$ is not chosen, [the triviality of the residue character at unchosen places](grh_omega_eq_one_of_not_is_chosen.md) gives $`\omega_w=1`$. Every integer power of the identity is the identity, so $`\omega_w^n=1`$ in this case. The two cases prove the equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L86-L90)

```lean
/-- For an integer n with 0 < |n| ≤ 8m and a finite place w of E, the residue character ω_w^n is
non-trivial if and only if w is a chosen place (`Data.IsChosen`). -/
lemma omega_zpow_ne_one (n : ℤ) (h : n ≠ 0 ∧ n.natAbs ≤ 8 * D.m := by omega) w : (D.ω ^ n) w ≠ 1 ↔
  D.IsChosen w := by
  by_cases D.IsChosen w <;> simp [*, ← orderOf_dvd_iff_zpow_eq_one, orderOf_ω, Int.natCast_dvd]
  use Nat.not_dvd_of_pos_of_lt (by lia) (h.2.trans_lt D.nat_lt_of_hasLogBound) ∘
    Parameters.N₁_mul_d_dvd_M_omega.trans
```
