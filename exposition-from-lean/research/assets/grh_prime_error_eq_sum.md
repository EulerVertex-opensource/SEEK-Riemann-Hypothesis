---
type: lemma
title: "Exact finite-sum formula for the prime error"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_prime_error, grh_lambda_class, grh_log_deriv_mean, grh_lambda_sum]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "primeError_eq_sum"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "60-64"
  statement_hash: "0be4964e4487"
  proof_hash: "7c0fcef3232c"
---

## Statement

Let $`d\in\mathbb N`$ be prime and let $`M\in\mathbb N`$ satisfy $`M\ne0`$. Write $`\lambda_{d,M}`$ for the [quadratic-character-weighted von Mangoldt function in the residue class](../definitions/grh_lambda_class.md), and $`C_{d,M}=\mathrm{Re}\Delta_{d,M}(1)`$, where $`\Delta_{d,M}`$ is the [mean difference of logarithmic derivatives](../definitions/grh_log_deriv_mean.md) and the argument $`1`$ is complex. Here $`\varphi(M)`$ is Euler's totient. For positive real $`x`$, the [prime error function](../definitions/grh_prime_error.md) is
```math
R_{d,M}(x)=\sum_{\nu=1}^{\lfloor x\rfloor}\frac{\lambda_{d,M}(\nu)}{\nu}-\frac1x\sum_{\nu=1}^{\lfloor x\rfloor}\lambda_{d,M}(\nu)-\frac{\log x}{\varphi(M)}-C_{d,M}.
```
For every $`A\in\mathbb N`$ and every $`z\in\mathbb R`$, if $`0< z`$ and $`z\le A`$, then
```math
R_{d,M}(z)=\sum_{\nu=1}^{A}\frac{\lambda_{d,M}(\nu)}{A}\left(\frac{A}{\nu}-\frac{A}{z}\right)^+-\frac{\log z}{\varphi(M)}-C_{d,M}.
```
Here $`t^+=\max(t,0)`$, the sums run over natural numbers with inclusive endpoints, and all divisions in these formulas are in $`\mathbb R`$. Empty sums are zero.

## Proof

Set $`N=\lfloor z\rfloor`$. Since $`z>0`$, this is the ordinary nonnegative integer floor. The hypotheses give $`A\ge z>0`$, so $`A`$ is nonzero. Since $`z\ge0`$, for natural $`\nu`$ we have $`\nu\le N`$ if and only if $`\nu\le z`$. In particular, $`N\le z\le A`$, hence $`N\le A`$.

Expanding the [normalized weighted sums](../definitions/grh_lambda_sum.md) $`S_{d,M,r}`$ at exponents $`0`$ and $`1`$, and using $`\nu\ne0`$ for $`1\le\nu\le N`$, yields
```math
S_{d,M,0}(z)=\sum_{\nu=1}^{N}\frac{\lambda_{d,M}(\nu)}{\nu},\qquad
S_{d,M,1}(z)=\frac1z\sum_{\nu=1}^{N}\lambda_{d,M}(\nu).
```
Distributing division over the finite sum and subtracting term by term therefore gives
```math
R_{d,M}(z)=\sum_{\nu=1}^{N}\lambda_{d,M}(\nu)\left(\frac1\nu-\frac1z\right)-\frac{\log z}{\varphi(M)}-C_{d,M}.
```
For $`1\le\nu\le N`$, we have $`0<\nu\le z`$. Consequently
```math
\frac A\nu-\frac Az=\frac{A(z-\nu)}{\nu z}\ge0,
```
so taking the positive part leaves this expression unchanged. Cancelling the nonzero factor $`A`$ gives
```math
\frac{\lambda_{d,M}(\nu)}{A}\left(\frac A\nu-\frac Az\right)^+=\lambda_{d,M}(\nu)\left(\frac1\nu-\frac1z\right).
```
For a natural number $`\nu`$ with $`N<\nu\le A`$, the same floor equivalence implies $`z<\nu`$. Thus $`A(z-\nu)/(\nu z)<0`$, and the corresponding positive part is zero. Splitting the sum over $`1\le\nu\le A`$ at $`N`$ now proves that its first $`N`$ terms equal the sum in the preceding expression for $`R_{d,M}(z)`$, while every remaining term vanishes. Substitution proves the identity. This also covers $`0< z<1`$, when $`N=0`$ and both weighted sums vanish.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L60-L64)

```lean
lemma primeError_eq_sum (A : ℕ) {z : ℝ} (u : 0 < z) (h : z ≤ A) : primeError d M z = ∑ ν ∈ Icc 1 A,
  lambdaClass d M ν * (A / ν - A / z)⁺ / A - z.log / φ M - re (logDerivMean d M 1) := by
  have := u.trans_le h
  simp [primeError, lambdaSum, sum_div, ← sum_sub_distrib]; apply sum_congr_of_eq_on_inter <;>
    simp +contextual [le_floor_iff u.le, field] <;> rify <;> grind
```
