---
type: definition
title: "Admissible scales, thick places, and auxiliary primes"
status: draft
depends_on: [grh_parameters_2, grh_parameters_n1, grh_parameters_place_class, grh_parameters_k, grh_parameters_c, grh_parameters_m_omega, grh_chowla_selberg_const]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "22-45"
  statement_hash: "b0d173f3bbdd"
  proof_hash: "45ed0f4d0b22"
uses_definitions: []
---

## Statement

Fix an [admissible parameter pair](grh_parameters_2.md) $`P`$ with $`N_0,d\in\mathbb N`$, where $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Write $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, and let $`c`$ be the real [parameter constant](grh_parameters_c.md) of $`P`$. It is defined by

```math
c=C(P)+(2d+6)+N_0+|C_{\mathrm{CS}}|+\sum_{w\in\mu^{\mathrm{prim}}_{N_0}}\bigl|\log|\Phi_{N_0}'(w)|\bigr|,
```

where $`C(P)`$ is the constant chosen for $`P`$ from the [jet-conjugate generator theorem](../assets/grh_exists_is_jet_conjugate_generator.md), $`C_{\mathrm{CS}}`$ is the [Chowla–Selberg constant](grh_chowla_selberg_const.md) of $`d`$, $`\Phi_{N_0}`$ is the cyclotomic polynomial of order $`N_0`$, and the sum is over the set $`\mu^{\mathrm{prim}}_{N_0}`$ of primitive $`N_0`$-th roots of unity in $`\mathbb C`$.

For $`s\in\mathbb N`$, put $`a_s=\ell_3(s)+5`$, $`N_1(s)=N_0\,3^{a_s}2^s`$ (the [cyclotomic order](grh_parameters_n1.md)), and $`M_\omega(s)=(N_0d)^{s+6}`$ (the [residue-character order parameter](grh_parameters_m_omega.md)). Here $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$ and $`\ell_3(0)=0`$. Let $`\mathcal P_s`$ be the group of infinite places of $`K(\zeta_{N_1(s)})`$, with its group structure transported from the Galois group over $`K`$. For a natural divisor $`q`$ of $`N_1(s)`$, let $`\mathrm{cyc}_q\colon\mathcal P_s\to(\mathbb Z/q\mathbb Z)^\times`$ be the [reduction modulo](grh_parameters_place_class.md) $`q`$ of the cyclotomic class, given by the cyclotomic identification with $`(\mathbb Z/N_1(s)\mathbb Z)^\times`$ followed by reduction modulo $`q`$. The convention for $`q=0`$ is $`\mathbb Z/0\mathbb Z=\mathbb Z`$.

An admissible datum $`D`$ over $`P`$ consists of three real logarithmic scales $`\log x,\log b,\log x_1`$, three natural numbers $`s,m,r`$, a finite subset $`\mathrm{Thick}\subseteq\mathcal P_s`$ of thick places, a function $`g\colon\{0,1\}\to\mathbb N`$, and an element $`\pi_G\in\mathcal O_K`$, and it is required that the following conditions hold. Natural numbers in real inequalities and intervals are viewed as real numbers. The real logarithm uses the convention $`\log 0=0`$ and $`\log(-t)=\log t`$ for $`t>0`$, and the real square root is $`0`$ on negative inputs.

- The exponent satisfies $`s\le 32\log x`$. The scales satisfy all five inequalities

  $`\displaystyle \begin{gathered} 10^{12}c\le\log\log b,\qquad 100\log\log b\le\log x,\qquad 10^6\log x\le\log x_1,\\ 10^6\log x_1\le\log b,\qquad 6\log\log x_1\le\log\log b. \end{gathered}`$

- The size and power conditions on $`m`$ and $`r`$ are

  $`\displaystyle m\in[\exp((\log x)/2),\,2\exp((\log x)/2)],\qquad r\in[\exp(5\log x),\,3\exp(5\log x)].`$

  There is a $`k\in\mathbb N`$ with $`m=2^{k+1}`$ and $`s=22(k+1)`$. There is an $`e'\in\mathbb N`$ with $`r=3^{e'+1}`$.

- For every $`q\in\mathbb N`$ with $`q\mid N_1(s)`$, if $`q\mid N_0\,3^{a_s}`$, then $`\mathrm{cyc}_q(\sigma)=-1`$ for every $`\sigma\in\mathrm{Thick}`$, with equality in the unit group modulo $`q`$.

- Let $`\varphi=\mathrm{cyc}_{2^{s+1}}`$, using the divisibility $`2^{s+1}\mid N_1(s)`$. For every $`i,j\in\mathbb N`$ with $`0< i< j\le324s`$, and for every $`\sigma,\tau,\rho\in\mathrm{Thick}`$, one has

  $`\displaystyle \varphi(\tau/\sigma)^j=\varphi(\rho/\sigma)^i\quad\Longrightarrow\quad\varphi(\tau/\sigma)=1,`$

  where the quotients are taken in the group of places.

- For every $`i\in\{0,1\}`$, the number $`g(i)`$ is prime, $`g(i)\equiv1\pmod{N_1(s)d}`$, $`M_\omega(s)^2\mid\max\{g(i)-1,0\}`$, and $`g(i)\in[(e^{\log b})^{10},\,(e^{\log b})^{11}]`$. The map $`g`$ is injective, so $`g(0)\ne g(1)`$.

- In $`\mathcal O_K`$, the element $`\pi_G`$ satisfies $`\pi_G\overline{\pi_G}=g(0)g(1)`$, where the bar denotes complex conjugation and the right-hand side is viewed in $`\mathcal O_K`$.

- For every real $`U\in[100\log b,\,2^s]`$, there exists a natural prime $`p`$ with $`p\equiv1\pmod{M_\omega(s)^2}`$ and $`\log p\in[U,\,U+\sqrt{\log b}]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L22-L45)

```lean
/-- Admissible data: scales x, x₁, b; exponent s and numbers m, r; thick places with a
three-term condition; primes g₀ ≠ g₁ and an integer of K of norm g₀g₁; existence of primes ≡
1 mod M_ω² in short windows. -/
structure Data (P : Parameters) where
  /-- `logX = log x`, `logB = log b`, `logX₁ = log x₁`: the sizes are chosen on the logarithmic
  scale. -/
  (logX logB logX₁ : ℝ) (s m r : ℕ) s_le : s ≤ 32 * logX
  thick : Finset _
  g : Fin 2 → ℕ
  piG : 𝓞 P.K
  scale : 1e12 * P.c ≤ log logB ∧ 100 * log logB ≤ logX ∧ 1e6 * logX ≤ logX₁ ∧ 1e6 * logX₁ ≤ logB ∧
    6 * log logX₁ ≤ log logB
  m_mem : ↑m ∈ Icc (exp (logX / 2)) (2 * exp (logX / 2))
  r_mem : ↑r ∈ Icc (exp (5 * logX)) (3 * exp (5 * logX))
  m_pow : ∃ e, m = 2 ^ (e + 1) ∧ s = (e + 1) * 22
  r_pow : ∃ e, r = 3 ^ (e + 1)
  thick_eq_neg_one_mod {m} (d : m ∣ P.N₁ s) : m ∣ P.N₀ * 3 ^ (.log 3 s + 5) → ∀ σ ∈ thick, P.placeClass d σ = -1
  three_term : let φ := P.placeClass P.two_pow_dvd_N₁; ∀ i j, 0 < i → i < j → j ≤ 324 * s →
         ∀ σ ∈ thick, ∀ τ ∈ thick, ∀ ρ ∈ thick, φ (τ / σ) ^ j = φ (ρ / σ) ^ i → φ (τ / σ) = 1
  g_prime i : (g i).Prime
  g_modEq_one i : g i ≡ 1 [MOD P.N₁ s * P.d]
  dvd_g_sub_one i : P.Mω s ^ 2 ∣ g i - 1
  g_injective : g.Injective
  g_mem i : ↑(g i) ∈ Icc (exp logB ^ 10) (exp logB ^ 11)
  norm_piG : piG * star piG = g 0 * g 1
  exists_prime_window : ∀ U ∈ Icc (100 * logB) (2 ^ s), ∃ p, p.Prime ∧ p ≡ 1 [MOD P.Mω s ^ 2] ∧
    log p ∈ Icc U (U + √logB)
```
