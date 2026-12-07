---
type: definition
title: "Lifted tame residue-character family"
status: draft
depends_on: [grh_data_omega, grh_data_tame_char, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftTamePart"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "222-222"
  statement_hash: "ddb97937516f"
  proof_hash: "f413a32351ca"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Write $`E`$ for the [CM field](grh_data_e.md) of $`D`$. For each finite place $`w`$ of $`E`$, let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$. A multiplicative character of $`k_w`$ with values in $`\mathbb C`$ is a character of $`k_w^\times`$ extended by zero at $`0`$. Characters multiply pointwise. The identity character is $`1`$ on $`k_w^\times`$ and $`0`$ at $`0`$.

Let $`\vartheta`$ be a [weight-zero tame character](grh_data_tame_char.md) for $`D`$ and $`j\in\mathbb N`$. The datum $`\vartheta`$ consists of a continuous circle-valued character $`\mu`$ of the norm-one adeles of $`E`$ that is trivial on the rational points, a finite set $`Q`$ of finite places, and a family of residue-field characters $`(\psi_w)_w`$. The weight-zero condition requires that only finitely many $`\psi_w`$ differ from the identity and that, for every norm-one adele $`u`$ with integral finite part, $`\mu(u)=\prod_w\psi_w(\mathrm{red}_w u)`$, where the product uses the finitely many nonidentity characters and $`\mathrm{red}_w u`$ is the residue of the finite component at $`w`$. The datum also requires $`\psi_w=1`$ for every $`w\notin Q`$, $`\overline w\notin Q`$ for every $`w\in Q`$, and $`\gcd(g_0g_1N,\prod_{w\in Q}|k_w|)=1`$, where $`N`$ is the [level](grh_data_n_2.md) and $`g_0,g_1`$ are the two primes of $`D`$.

Put $`M=(N_0d)^{s+6}`$, with $`N_0,d`$ from $`P`$ and $`s`$ the tower exponent of $`D`$. A finite place is chosen if its prime ideal contains the image of the conjugate of $`\pi_G`$. At each chosen place $`w`$, let $`T_w`$ be the character of order $`M^2`$ selected by the defining choice of the [residue characters](grh_data_omega.md) $`\omega_w`$, and set $`\omega_w=T_w^M`$. At every other finite place, set $`\omega_w=1`$. We write $`(\mu_{j,w})_w`$ for the lifted tame part, the family defined at every finite place $`w`$ by

```math
\mu_{j,w}
=\omega_w^{\,j}\psi_w,
```

a complex-valued multiplicative character of $`k_w`$. The exponent is $`j`$ viewed as an integer and the power is taken in the character group. For $`j=0`$ the resulting family is $`(\psi_w)_w`$. Every component has value $`0`$ at the zero element of its residue field.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L222-L222)

```lean
/-- The family of residue field characters ω_w^j ϑ_w, with ϑ_w the tame part of ϑ; it is the
tame part of μ_j⁰ϑ. -/
def liftTamePart ϑ (j : ℕ) := D.ω ^ (j : ℤ) * TameChar.ψ ϑ
```
