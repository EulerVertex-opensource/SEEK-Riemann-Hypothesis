---
type: lemma
title: "A served prime gives an order divisible by m"
status: draft
source:
  kind: note
depends_on: [grh_chi_k_eq_one_of_dvd, grh_is_coprime_n0_of_not_dvd, grh_two_pow_dvd_n1, grh_place_class_place_of_int]
uses_definitions: [grh_parameters_2, grh_data_2, grh_is_served, grh_data_place_of_int, grh_data_phi, grh_is_short_prime, grh_parameters_place_class]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.IsServed.m_dvd_orderOf"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "21-28"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with number of theta lifts $`m`$. Let $`p`$ be a prime number. If $`p`$ is [served](../definitions/grh_is_served.md) for $`D`$, then $`m`$ divides the order of the [infinite place](../definitions/grh_data_place_of_int.md) $`\sigma_{-p}`$ attached to the integer $`-p`$ in the group $`\Phi`$ of [infinite places](../definitions/grh_data_phi.md) of $`E`$, which is identified with $`(\mathbb Z/N_1\mathbb Z)^\times`$.

## Proof

Write $`s`$ for the exponent of $`D`$ and $`N_1=N_1(s)`$. By the definition of [admissible data](../definitions/grh_data_2.md) there is $`e\in\mathbb N`$ with $`m=2^{e+1}`$ and $`s=22(e+1)`$. Since $`p`$ is [served](../definitions/grh_is_served.md), we have $`\chi_K(p)=-1`$ and $`p`$ is [not short](../definitions/grh_is_short_prime.md): $`m\nmid p-1`$ and $`m\nmid p+1`$ (here $`p\ge2`$, so $`\max(p-1,0)=p-1`$).

**Step 1: $`(-p)^o\equiv1\pmod{2^{s+1}}`$, where $`o`$ is the order of $`\sigma_{-p}`$.** If $`p`$ divided $`N_1(0)`$, then $`\chi_K(p)=1`$ by [primes dividing](grh_chi_k_eq_one_of_dvd.md) $`N_1`$ split in $`K`$, contradicting $`\chi_K(p)=-1`$. Hence $`p\nmid N_1(0)`$, and by [coprimality](grh_is_coprime_n0_of_not_dvd.md) with $`N_0`$ $`p`$ is coprime to $`N_0`$, so $`-p`$ is coprime to $`N_0`$ as well. By [the power of two dividing](grh_two_pow_dvd_n1.md) $`N_1`$, $`2^{s+1}\mid N_1`$, so the [class map](../definitions/grh_parameters_place_class.md) $`\mathrm{cyc}_{2^{s+1}}\colon\Phi\to(\mathbb Z/2^{s+1}\mathbb Z)^\times`$ is a group homomorphism, and by [the class of the place attached to an integer](grh_place_class_place_of_int.md) it sends $`\sigma_{-p}`$ to the class of $`-p`$. The group $`\Phi`$ is finite, so $`o=\mathrm{ord}(\sigma_{-p})\ge1`$ and $`\sigma_{-p}^o=1`$; applying $`\mathrm{cyc}_{2^{s+1}}`$ gives $`(-p)^o\equiv1\pmod{2^{s+1}}`$.

**Step 2 (claim).** *Let $`q\in\mathbb Z`$, $`o\ge1`$ and $`s\in\mathbb N`$ with $`q^o\equiv1\pmod{2^{s+1}}`$. Then $`2^s\mid(q-1)o`$ or $`2^s\mid(q+1)o`$.*

*Proof of the claim.* The congruence modulo $`2`$ forces $`q`$ to be odd. Exactly one of $`q-1,q+1`$ is divisible by $`4`$; write it $`q-\eta`$ with $`\eta=\pm1`$, so that $`v_2(q+\eta)=1`$. Also $`q^{2o}\equiv1\pmod{2^{s+1}}`$. By the lifting-the-exponent formula for the prime $`2`$ (for odd $`q`$ and even $`n`$, $`v_2(q^n-1)=v_2(q-1)+v_2(q+1)+v_2(n)-1`$), applied with $`n=2o`$,
```math
v_2(q^{2o}-1)=v_2(q-\eta)+v_2(q+\eta)+v_2(o)=v_2\bigl((q-\eta)o\bigr)+1 .
```
Hence $`s+1\le v_2((q-\eta)o)+1`$, that is, $`2^s\mid(q-\eta)o`$. $`\square`$

**Step 3.** Apply the claim with $`q=-p`$: $`2^s`$ divides $`(-p-1)o`$ or $`(-p+1)o`$, that is, $`2^s\mid(p+1)o`$ or $`2^s\mid(p-1)o`$. Let $`\delta\in\{p-1,p+1\}`$ be the corresponding factor; it is a positive integer and $`2^{e+1}=m\nmid\delta`$, so $`v_2(\delta)\le e`$. Therefore
```math
v_2(o)\ge s-v_2(\delta)\ge 22(e+1)-e\ge e+1,
```
so $`m=2^{e+1}`$ divides $`o`$, the order of $`\sigma_{-p}`$ in $`\Phi`$.

## Formalization

```lean
lemma Data.IsServed.m_dvd_orderOf [hq : Fact p.Prime] (h : D.IsServed p) :
  D.m ∣ orderOf (D.placeOfInt (-p)) :=
```
