---
type: lemma
title: "Triviality of the CM multiplier on the lattice images under the quadratic generator and its conjugate"
status: draft
source:
  kind: note
depends_on: [grh_multiplier_eq_neg_sigma_sign]
uses_definitions: [grh_multiplier, grh_sigma_sign, grh_cm_lattice, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.multiplier_quadGen_mul"
  module: "Lib.CM.Sigma.CurveTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/CurveTheta.lean"
  lines: "363-367"
  statement_hash: "93eea057cf9c"
  proof_hash: "2708045750f2"
---

## Statement

Let $`d\in\mathbb N`$, let $`C`$ be a [CM lattice](../definitions/grh_cm_lattice.md) for $`d`$ with period lattice $`\Lambda_C\subseteq\mathbb C`$, and let $`z\in\mathbb C`$. Assume that $`d`$ is a prime congruent to $`7`$ modulo $`8`$. Let $`\omega_d=(1+i\sqrt d)/2`$ be the quadratic generator. For every $`a\in\mathbb C`$, if $`a=\omega_d`$ or $`a=\overline{\omega_d}`$, and $`z\in\Lambda_C`$, then $`\chi_C(az)=1`$, where $`\chi_C`$ is the [multiplier](../definitions/grh_multiplier.md) of $`C`$.

## Proof

Let $`t`$ be the distinguished point of $`C`$ and let $`L`$ be its period pair. Let $`\varepsilon_L(w)`$ denote the [sigma sign](../definitions/grh_sigma_sign.md); by definition, $`\varepsilon_L(w)`$ is $`1`$ when $`w/2\in\Lambda_C`$ and $`-1`$ otherwise. Since $`d`$ is a prime congruent to $`7`$ modulo $`8`$, we have $`d\equiv 3\pmod 4`$ and $`d\ne0`$, so $`(1+d)/4`$ is an integer. Both $`\omega_d=(1+i\sqrt d)/2`$ and its complex conjugate $`\overline{\omega_d}=(1-i\sqrt d)/2=1-\omega_d`$ lie in $`K_d=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$. They satisfy $`\omega_d+\overline{\omega_d}=1`$ and $`\omega_d\overline{\omega_d}=(1+i\sqrt d)(1-i\sqrt d)/4=(1+d)/4\in\mathbb Z`$, so both are roots of the monic integer polynomial $`X^2-X+(1+d)/4\in\mathbb Z[X]`$. Hence $`\omega_d`$ and $`\overline{\omega_d}`$ are integral over $`\mathbb Z`$ and belong to the ring of integers $`\mathcal O_{K_d}\subseteq\mathbb C`$. Since $`d\ne0`$, the defining conditions of a CM lattice show that multiplication by either number preserves $`\Lambda_C`$. In particular, $`az\in\Lambda_C`$, so [the description](grh_multiplier_eq_neg_sigma_sign.md) of $`\chi_C`$ on the lattice by the shifted sigma sign gives
```math
\chi_C(az)=-\varepsilon_L(2t+az).
```

Set $`b=\overline a`$ and $`n=\lfloor d/8\rfloor+1`$. The numbers $`a`$ and $`b`$ are $`\omega_d`$ and $`\overline{\omega_d}`$ in one of the two orders. Using $`d=8\lfloor d/8\rfloor+7`$ and the formula for $`\omega_d`$, we obtain
```math
ba=\omega_d\overline{\omega_d}=\frac{(1+i\sqrt d)(1-i\sqrt d)}{4}=\frac{1+d}{4}=2n.
```
Suppose $`u=(2t+az)/2`$ belongs to $`\Lambda_C`$. Then $`bu\in\Lambda_C`$ because multiplication by $`b`$ preserves $`\Lambda_C`$. Also $`nz\in\Lambda_C`$ because $`z\in\Lambda_C`$ and $`n`$ is a natural number. Closure under subtraction and the identity $`ba=2n`$ give
```math
bu-nz=bt+\frac{ba}{2}z-nz=bt\in\Lambda_C.
```
The defining conditions of a CM lattice say that neither $`\omega_d t`$ nor $`\overline{\omega_d}\,t`$ lies in $`\Lambda_C`$ when $`d\ne0`$. Since $`b`$ is one of these two multipliers, this contradicts $`bt\in\Lambda_C`$. Therefore $`(2t+az)/2\notin\Lambda_C`$, so $`\varepsilon_L(2t+az)=-1`$ and $`\chi_C(az)=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/CurveTheta.lean#L363-L367)

```lean
lemma multiplier_quadGen_mul [PrimeSevenModEight d] {a} (h : a = quadGen d ∨ a = conj (quadGen d))
  (hl : z ∈ C.Λ) : C.multiplier (a * z) = 1 := @C.5 _ a (by grind [quadGen_mem_quadInt,
  conj_mem_quadInt]) |> fun e ↦ by grind [multiplier_eq_neg_sigmaSign, sigmaSign, conj_quadGen,
  mul_conj, → fun k ↦ sub_mem (sub_mem k (e k)) (nsmul_mem hl (d / 8).succ), show (quadGen d).normSq
  = (2 * (d / 8).succ : ℂ) by simp [quadGen, normSq]; norm_cast; grind [PrimeSevenModEight]]
```
