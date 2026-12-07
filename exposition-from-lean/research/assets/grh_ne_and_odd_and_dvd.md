---
type: lemma
title: "Prime exclusion, parity, and order divisibility for a collision"
status: draft
source:
  kind: note
depends_on: [grh_ne_d_of_place_class_eq, grh_place_of_int_mul_mem_tops_iff]
uses_definitions: [grh_is_collision, grh_data_o0, grh_tops, grh_parameters_place_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsCollision.ne_and_odd_and_dvd"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "121-122"
  statement_hash: "c2670f7a8419"
  proof_hash: "16d85382cbdf"
---

## Statement

Let $`P`$ be a parameter tuple and $`D`$ admissible data for $`P`$. Let $`d`$ be the prime and $`N_0`$ the modulus of $`P`$, and $`N_1=N_1(s)`$, where $`s`$ is the exponent of $`D`$. Let $`\Phi=\Phi_D`$ be the group of infinite places of the CM field $`E`$ of $`D`$, identified with $`(\mathbb Z/N_1\mathbb Z)^\times`$, and let $`\mathrm{cyc}_{N_0}`$ be the [class map](../definitions/grh_parameters_place_class.md) given by reduction modulo $`N_0`$. Put $`\mathrm{Tops}=\{\tau\in\Phi:\mathrm{cyc}_{N_0}(\tau)=1\}`$, the set of [top places](../definitions/grh_tops.md). For an integer $`a`$, write $`\sigma_a`$ for the place corresponding to the class of $`a`$ when $`\gcd(a,N_1)=1`$, and for the identity place otherwise. Let $`o_0(p)`$ be the [multiplicative order](../definitions/grh_data_o0.md) of $`\mathrm{cyc}_{N_0}(\sigma_{-p})`$.

For every $`e,p\in\mathbb N`$, every finite subset $`A\subseteq\Phi`$, and every $`\tau\in\Phi`$, suppose that $`e>0`$, that $`e`$ is odd or $`p=d`$, and that both $`\tau`$ and $`\sigma_{-p^e}\tau`$ belong to $`\mathrm{Tops}\setminus A`$, that is, $`(p,e)`$ gives a [collision](../definitions/grh_is_collision.md) at $`\tau`$ outside $`A`$. Here $`-p^e`$ is formed in $`\mathbb Z`$. Then $`p\ne d`$, $`e`$ is odd, and $`o_0(p)\mid e`$.

## Proof

The two memberships in $`\mathrm{Tops}\setminus A`$ give $`\mathrm{cyc}_{N_0}(\tau)=\mathrm{cyc}_{N_0}(\sigma_{-p^e}\tau)=1`$. Since $`\mathrm{cyc}_{N_0}`$ is a homomorphism, it follows that $`\mathrm{cyc}_{N_0}(\sigma_{-p^e})=1`$.

Suppose $`p=d`$. The parameter conditions give $`18480\mid N_0`$, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. In particular, $`8\mid 2(d+1)`$ and $`3\mid 2(d+1)`$, so $`4\mid d+1`$ and $`3\mid d+1`$. The prime $`d`$ is therefore distinct from $`2`$ and $`3`$. If $`d`$ divided $`N_0`$, it would divide $`2(d+1)`$ and hence divide $`2`$, a contradiction. Since $`N_1`$ is $`N_0`$ times powers of $`2`$ and $`3`$, $`d`$ is coprime to $`N_1`$. Thus $`\sigma_{-d^e}`$ corresponds to the class of $`-d^e`$, and $`\mathrm{cyc}_{N_0}(\sigma_{-d^e})=1`$ gives $`-d^e\equiv 1\pmod{N_0}`$.

Because $`d`$ is odd, $`d^2-1=(d-1)(d+1)`$ is a multiple of $`2(d+1)`$, so $`d^2\equiv 1\pmod{N_0}`$. If $`e`$ is even, then $`-d^e\equiv -1\pmod{N_0}`$. Its congruence to $`1`$ would force $`N_0\mid 2`$, which is impossible since $`4\mid N_0`$. If $`e`$ is odd, then $`-d^e\equiv -d\pmod{N_0}`$, so its congruence to $`1`$ would force $`N_0\mid d+1`$. Both cases are impossible, proving $`p\ne d`$.

The hypothesis that $`e`$ is odd or $`p=d`$ now gives that $`e`$ is odd. Apply the [preservation of top places under odd powers](grh_place_of_int_mul_mem_tops_iff.md) with this odd exponent and $`\tau\in \mathrm{Tops}`$. It identifies $`\sigma_{-p^e}\tau\in \mathrm{Tops}`$ with $`o_0(p)\mid e`$. The product belongs to $`\mathrm{Tops}`$ by hypothesis, so the divisibility follows.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L121-L122)

```lean
/-- If (τ, e) is a collision at p outside ev, then p ≠ d, e is odd and o₀ divides e. -/
lemma Data.IsCollision.ne_and_odd_and_dvd {p ev τ} (h : D.IsCollision p ev τ e) : p ≠ P.d ∧ Odd e ∧
  D.o₀ p ∣ e := by grind [IsCollision, tops, ne_d_of_placeClass_eq, placeOfInt_mul_mem_tops_iff]
```
