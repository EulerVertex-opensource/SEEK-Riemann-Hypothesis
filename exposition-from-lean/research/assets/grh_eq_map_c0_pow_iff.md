---
type: lemma
title: "A Legendre-symbol criterion for iterated Frobenius powers"
status: draft
source:
  kind: note
depends_on: [lib_quadratic_reciprocity]
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "QuadField.eq_map_c₀_pow_iff"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "54-60"
  statement_hash: "02ef97a7673d"
  proof_hash: "bf2e2159b752"
---

## Statement

Let $`d,p\in\mathbb N`$ be primes with $`d\equiv 7\pmod 8`$. Let $`R`$ be a commutative ring of characteristic $`p`$, and assume $`p\ne 2`$. Put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, let $`c_0\in\mathcal O_K`$ be the algebraic integer $`(1+i\sqrt d)/2`$, and let $`\sqrt{-d}=2c_0-1\in\mathcal O_K`$ be the distinguished square root of $`-d`$. Write $`\chi_K`$ for the quadratic character modulo $`d`$. For every unital ring homomorphism $`\varphi\colon\mathcal O_K\to R`$, every $`n\in\mathbb N`$, and every $`x\in R`$,
```math
x=\varphi(c_0)^{p^n}\quad\Longleftrightarrow\quad 2x-1=\chi_K(p)^n\,\varphi(\sqrt{-d}).
```
The character $`\chi_K`$ is evaluated at the residue class of $`p`$ modulo $`d`$ and its integer value is mapped into $`R`$ before taking the power. The statement includes $`p=d`$ and $`n=0`$, with $`a^0=1`$ for every $`a\in R`$.

## Proof

Put $`s=\varphi(\sqrt{-d})`$ and $`c=\varphi(c_0)`$, so that $`2c-1=s`$, and by the square of $`\sqrt{-d}`$ under a ring map, $`s^2=-d_R`$, where $`d_R`$ is the image of $`d`$ under the canonical map $`\mathbb Z\to R`$. Since $`R`$ has characteristic $`p`$, the map $`F(r)=r^p`$ is a ring endomorphism of $`R`$ fixing the prime field $`\mathbb F_p`$, and $`r^{p^n}=F^n(r)`$. As $`p\ne2`$, the element $`2`$ is a unit of $`R`$.

We first show that $`F(s)=\chi_K(p)\,s`$. Since $`p`$ is odd, $`s^p=s\,(s^2)^{(p-1)/2}=s\,(-d)^{(p-1)/2}`$, computed in $`\mathbb F_p\subseteq R`$. By Euler's criterion, $`(-d)^{(p-1)/2}`$ is the Legendre symbol $`\bigl(\tfrac{-d}{p}\bigr)`$, which is $`0`$ if $`p=d`$. If $`p=d`$, then $`\chi_K(p)=0`$ as well. If $`p\ne d`$, then $`p`$ and $`d`$ are distinct odd primes, and the first supplementary law and [quadratic reciprocity](../library/ireland_classical_introduction/assets/lib_quadratic_reciprocity.md) give

```math
\Bigl(\frac{-d}{p}\Bigr)=(-1)^{\frac{p-1}2}\Bigl(\frac dp\Bigr)=(-1)^{\frac{p-1}2}(-1)^{\frac{p-1}2\cdot\frac{d-1}2}\Bigl(\frac pd\Bigr)=\Bigl(\frac pd\Bigr)=\chi_K(p),
```

because $`\frac{d-1}2`$ is odd for $`d\equiv7\pmod8`$, and the last equality is the description of $`\chi_K`$ by the Legendre symbol. In both cases $`F(s)=\chi_K(p)s`$. Since $`\chi_K(p)\in\{0,\pm1\}`$ is fixed by $`F`$, induction on $`n`$ gives $`s^{p^n}=F^n(s)=\chi_K(p)^n s`$, including $`n=0`$.

Since $`F^n`$ fixes $`1`$ and $`2`$, we get $`2c^{p^n}-1=F^n(2c-1)=F^n(s)=\chi_K(p)^n s`$. Hence $`x=c^{p^n}`$ implies $`2x-1=\chi_K(p)^ns`$. Conversely, $`2x-1=\chi_K(p)^ns`$ gives $`2x=2c^{p^n}`$, so $`x=c^{p^n}`$ because $`2`$ is a unit. Compared with the cited reciprocity law, the identity is taken in an arbitrary ring of characteristic $`p`$ and iterated $`n`$ times, and the case $`p=d`$ is covered by the vanishing of both symbols.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L54-L60)

```lean
/-- Let d be a prime ≡ 7 mod 8, p an odd prime, φ : 𝓞_K → R a ring map to characteristic p, ε =
(1 + √−d)/2. Then x = φ(ε)^{p^n} if and only if 2x − 1 = (p/d)^n (2φ(ε) − 1). -/
lemma QuadField.eq_map_c₀_pow_iff n x : x = φ (c₀ d) ^ p ^ n ↔ 2 * x - 1 =
  chiK d p ^ n * φ (sqrtNegDInt d) := by
  rw [show _ * φ _ = φ (sqrtNegDInt d) ^ p ^ n by induction n <;> simp_all [pow_succ', pow_mul,
    mul_assoc, ← iterateFrobenius_def, ← pow_sub_one_mul hp.1.ne_zero,
    ← legendreSym_eq_pow_of_sq_eq_neg h2 (map_sqrtNegDInt_sq φ), -map_sub]]
  simp [← iterateFrobenius_def, IsUnit.mul_right_inj, map_ofNat, *, CharP.isUnit_ofNat_iff,
    p.prime_dvd_prime_iff_eq, Fact.out]
```
