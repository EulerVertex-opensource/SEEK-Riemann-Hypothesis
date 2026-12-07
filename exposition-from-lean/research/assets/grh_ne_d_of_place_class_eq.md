---
type: lemma
title: "An unchanged place class modulo $N_0$ forces $p\\ne d$"
status: draft
source:
  kind: note
depends_on: [grh_pow_d_ne_neg_one, grh_place_class_place_of_int, grh_coprime_n1_d]
uses_definitions: [grh_data_place_of_int, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.ne_d_of_placeClass_eq"
  module: "New.Curve.DepthPairs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/DepthPairs.lean"
  lines: "18-21"
  statement_hash: "b159114ec136"
  proof_hash: "f137e608da16"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$ of exponent $`s`$. Write $`\Phi_s`$ for the group of infinite places of the field $`E`$ of $`D`$ and $`\chi=\mathrm{cyc}_{N_0}\colon\Phi_s\to(\mathbb Z/N_0\mathbb Z)^\times`$ for the place class homomorphism given by reduction from modulus $`N_1(s)=N_0\cdot3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md), to modulus $`N_0`$. For an integer $`\nu`$, write $`\sigma_\nu`$ for the [place attached](../definitions/grh_data_place_of_int.md) to $`\nu`$: the place corresponding to its residue class modulo $`N_1(s)`$ when that class is a unit, and the identity place otherwise. For any $`p,e\in\mathbb N`$ and any $`\rho\in\Phi_s`$, if
```math
\chi\bigl(\sigma_{-p^e}\,\rho\bigr)=\chi(\rho),
```
where $`-p^e`$ is formed in $`\mathbb Z`$, then $`p\ne d`$.

## Proof

The divisibility $`N_0\mid N_1(s)`$ used to define $`\chi`$ comes from the defining factorization of $`N_1(s)`$, so the target of $`\chi`$ is the unit group modulo $`N_0`$. Suppose $`p=d`$. Since $`N_0`$ divides $`N_1(0)`$ and the [coprimality of the enlarged modulus](grh_coprime_n1_d.md) and $`d`$ gives $`\gcd(N_1(0),d)=1`$, every common divisor of $`d`$ and $`N_0`$ divides $`1`$. Thus $`d`$ and $`N_0`$ are coprime. Coprimality with $`N_0`$ is preserved under taking powers, including the zeroth power, and under negation in $`\mathbb Z`$. Therefore $`-d^e`$ and $`N_0`$ are coprime as integers.

By multiplicativity of $`\chi`$, the assumed equality becomes
```math
\chi\bigl(\sigma_{-d^e}\bigr)\,\chi(\rho)=\chi(\rho).
```
Cancel the unit $`\chi(\rho)`$ to obtain $`\chi(\sigma_{-d^e})=1`$. By the [reduction of the place attached to a coprime integer](grh_place_class_place_of_int.md), applied with the coprimality just proved and the divisor $`N_0`$ of $`N_1(s)`$, the underlying residue of this unit is $`-d^e`$ in $`\mathbb Z/N_0\mathbb Z`$. Hence $`-d^e=1`$ in that ring, or equivalently $`d^e=-1`$. This contradicts the fact that [no power](grh_pow_d_ne_neg_one.md) of $`d`$ is congruent to $`-1`$ modulo $`N_0`$, at exponent $`e`$. Therefore $`p\ne d`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/DepthPairs.lean#L18-L21)

```lean
lemma Data.ne_d_of_placeClass_eq {e σ} (h : P.placeClass ⟨_, rfl⟩ (D.placeOfInt (-p ^ e) * σ) =
  P.placeClass ⟨_, rfl⟩ σ) : p ≠ P.d :=
  (pow_d_ne_neg_one e <| by simpa [·, Units.ext_iff, placeClass_placeOfInt, neg_eq_iff_eq_neg,
  (P.coprime_N₁_d 0).coprime_mul_right.symm.cast.pow_left.neg_left] using h)
```
