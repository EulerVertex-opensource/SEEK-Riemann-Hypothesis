---
type: lemma
title: "The modulus power of an integer twist at a finite place"
status: draft
source:
  kind: note
depends_on: [grh_order_of_omega, grh_omega_eq_one_of_not_is_chosen]
uses_definitions: [grh_data_omega, grh_is_chosen, grh_parameters_2, grh_data_2, grh_data_e, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.omega_zpow_mul_pow_eq_one"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "84-85"
  statement_hash: "6e68b98ac0cd"
  proof_hash: "9198c5a65229"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`s`$ be the tower exponent of $`D`$, let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$, and set $`M=M_\omega(s)=(N_0d)^{s+6}`$. For each finite place $`v`$ of $`E`$, let $`k_v`$ be the residue field of the completion $`E_v`$. Write $`\omega=(\omega_v)_v`$ for the family of [residue characters](../definitions/grh_data_omega.md), complex-valued multiplicative characters on the $`k_v`$. At a [chosen](../definitions/grh_is_chosen.md) place $`v`$, the character $`\omega_v`$ is the $`M`$-th power of the fixed character of order $`M^2`$ used in the definition. The chosen places are the prime divisors of $`\overline{\pi_G}`$, the [conjugate of the level element](../definitions/grh_pi_g_bar.md) $`\pi_G`$ viewed in $`\mathcal O_E`$. At every other place, $`\omega_v`$ is the identity character.

Let $`w`$ be any finite place of $`E`$, let $`\psi=(\psi_v)_v`$ be any family of multiplicative characters $`\psi_v\colon k_v\to\mathbb C`$, one for each finite place $`v`$, and let $`n\in\mathbb Z`$. If $`\psi_w=1`$, then

```math
\bigl((\omega^{\,n}\psi)_w\bigr)^M=1.
```

Products and integer powers of families are taken componentwise. The symbol $`1`$ denotes the identity character, which is $`1`$ on $`k_w^\times`$ and $`0`$ at zero.

## Proof

Evaluation at $`w`$ gives $`(\omega^{\,n}\psi)_w=\omega_w^n\psi_w=\omega_w^n`$, using the hypothesis on $`\psi_w`$. If $`w`$ is chosen, [the exact order of the residue character at a chosen place](grh_order_of_omega.md) gives $`\mathrm{ord}(\omega_w)=M`$, so $`\omega_w^M=1`$. The group power law gives

```math
\bigl(\omega_w^n\bigr)^M=\bigl(\omega_w^M\bigr)^n=1,
```

since the two iterated powers have exponents $`nM`$ and $`Mn`$, respectively. This law applies to negative $`n`$ as well, with integer powers defined using the group inverse. If $`w`$ is not chosen, [the triviality of the residue character at unchosen places](grh_omega_eq_one_of_not_is_chosen.md) gives $`\omega_w=1`$, and therefore $`\bigl(\omega_w^n\bigr)^M=1`$ in this case too.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L84-L85)

```lean
lemma omega_zpow_mul_pow_eq_one {ψ} (n : ℤ) (h : ψ w = 1) : (D.ω ^ n * ψ) w ^ P.Mω D.s = 1 := by
  by_cases D.IsChosen w <;> simp_all [← @orderOf_ω _ _ w]
```
