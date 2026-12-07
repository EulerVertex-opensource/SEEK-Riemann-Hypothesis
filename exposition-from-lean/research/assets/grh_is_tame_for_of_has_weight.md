---
type: lemma
title: "Tameness at the modulus of a twist"
status: draft
source:
  kind: note
depends_on: [grh_nonempty_modulus_places, grh_places_modulus_eq_union, grh_level_norm_mem_and_not_mem_of_mem_q]
uses_definitions: [grh_data_twist, grh_is_chosen, grh_is_tame_for, grh_data_u1d52a, grh_char_of_tame_part, grh_data_tame_char, grh_parameters_2, grh_data_2, grh_has_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isTameFor_of_hasWeight"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "105-108"
  statement_hash: "b2c192c20f53"
  proof_hash: "c6c6cff48f68"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`c\in\mathbb N`$ satisfy $`c\ne 0`$. Let $`E`$ be the CM field of $`D`$, with its prescribed CM type. Let $`\nu`$ be a continuous circle-valued character of the norm-one adelic group of $`E`$, trivial on the diagonally embedded norm-one elements of $`E`$. Let $`\gamma`$ be an integer-valued function on the infinite places of $`E`$, and let $`\psi=(\psi_w)_w`$ be a family of complex-valued multiplicative characters of the residue fields $`k_w`$ of $`E`$, indexed by all finite places $`w`$. For these characters, $`1`$ denotes the character that is one on units and zero on nonunits.

Let $`\vartheta\in\mathrm{Twist}`$ be a [twist](../definitions/grh_data_twist.md) for $`D`$, with finite set of places $`Q=Q(\vartheta)`$ and residue-character family $`\psi^\vartheta=(\psi^\vartheta_w)_w`$. Write $`C_D`$ for the chosen places, namely the prime divisors in $`\mathcal O_E`$ of the complex conjugate $`\overline{\pi_G}`$ of $`\pi_G`$. Put $`\rho_w=\psi_w\psi^\vartheta_w`$. Assume that $`\nu`$ has [weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame part $`\rho`$, and that for every finite place $`w`$,
```math
\psi_w\ne 1\quad\Longleftrightarrow\quad w\in C_D.
```
Here the weight condition means that $`\{w:\rho_w\ne 1\}`$ is finite and that every norm-one adele $`u`$ with integral finite part satisfies
```math
\nu(u)=\left(\prod_{v\mid\infty}u_v^{\gamma(v)}\right)\prod_w^{\mathrm f}\rho_w(u\bmod w),
```
where $`\prod^{\mathrm f}`$ is the finitary product of an indexed family. It multiplies the factors different from one when there are finitely many and returns one when there are infinitely many.

Let $`\mathfrak m`$ be the modulus of the underlying tame character $`\vartheta^{\mathrm{tame}}`$ with exponent $`c`$, namely the product of the chosen primes raised to the $`c`$th power, multiplied by the product of the primes in $`Q`$. Define the character $`\chi`$ of $`\mathcal O_E/\mathfrak m`$ by
```math
\chi(x)=\prod_{w\mid\mathfrak m}^{\mathrm f}\rho_w(x\bmod w).
```
Then $`\nu`$ is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m`$ with weight $`\gamma`$ and character $`\chi`$. That is, $`\mathfrak m`$ has at least one finite prime divisor, and there exists a residue-character family $`\eta`$ such that $`\nu`$ has weight $`\gamma`$ with tame part $`\eta`$, $`\eta_w\ne 1`$ exactly at the finite places dividing $`\mathfrak m`$, and $`\chi=\prod_{w\mid\mathfrak m}\eta_w`$ is the [character of the tame part](../definitions/grh_char_of_tame_part.md) $`\eta`$.

## Proof

By [the nonemptiness of the places of the modulus](grh_nonempty_modulus_places.md), the assumption $`c\ne 0`$ gives at least one finite place dividing $`\mathfrak m`$. By [the description of the places of the modulus](grh_places_modulus_eq_union.md), the set of these places is $`C_D\cup Q`$. The two sets are disjoint. Indeed, for $`w\in Q`$, [the level-norm membership criterion](grh_level_norm_mem_and_not_mem_of_mem_q.md) gives $`\overline{\pi_G}\notin w`$, whereas the definition of [chosen places](../definitions/grh_is_chosen.md) puts $`w\in C_D`$ exactly when $`\overline{\pi_G}\in w`$.

Take $`\eta=\rho`$. If $`w\in C_D`$, then $`\psi_w\ne 1`$ by hypothesis and $`w\notin Q`$ by disjointness. The definition of a tame character requires $`\psi^\vartheta_w=1`$ for $`w\notin Q`$, so $`\eta_w=\psi_w\ne 1`$. If $`w\in Q`$, then $`w\notin C_D`$ and the assumed equivalence gives $`\psi_w=1`$. The definition of a twist requires $`\psi^\vartheta_w\ne 1`$ for $`w\in Q`$, so $`\eta_w=\psi^\vartheta_w\ne 1`$. Outside $`C_D\cup Q`$, both factors are the identity character by the same equivalence and the same requirement on tame characters, so $`\eta_w=1`$. Thus $`\eta_w\ne 1`$ holds exactly at the finite places dividing $`\mathfrak m`$.

The assumed weight relation supplies the weight condition for this witness. The equality $`\chi=\prod_{w\mid\mathfrak m}\eta_w`$ holds by the definition of $`\chi`$, since both characters are obtained by forming the character of the tame part from the same family $`\rho`$. Together with nonemptiness and the support equivalence, this gives every clause of tameness.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L105-L108)

```lean
lemma isTameFor_of_hasWeight {ν γ ψ} (ϑ : D.Twist) (H : ν.HasWeight γ (ψ * ϑ.ψ)) (b : ∀ w, ψ w ≠ 1 ↔
  D.IsChosen w) : IsTameFor (D.𝔪 ϑ c) ν γ (Modulus.charOfTamePart _ (ψ * ϑ.ψ)) :=
  ⟨nonempty_modulus_places, _, H, by grind [places_modulus_eq_union, Pi.mul_def, Twist, TameChar,
  IsChosen, → levelNorm_mem_and_notMem_of_mem_Q], rfl⟩
```
