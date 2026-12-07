---
type: lemma
title: "Generalized Riemann hypothesis for Dirichlet L-functions in half-plane form"
status: draft
source:
  kind: note
depends_on: [grh_entire_l_ne_zero_of_prime_error_le, grh_eventually_prime_error_le_rpow, grh_coprime_n1_d, grh_analytic_at_entire_l, grh_quad_twist_apply]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet, grh_entire_l, grh_parameters_2, grh_tower_deg, grh_prime_error, grh_log_deriv_mean, grh_parameters_n1, grh_dirichlet_l_nonvanishing_right_of_half]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "New.grh"
  module: "New.Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Main.lean"
  lines: "174-190"
  statement_hash: "1dc903cf3752"
  proof_hash: "5773a6611812"
---

## Statement

For every positive integer $`N`$, every complex-valued Dirichlet character $`\chi`$ modulo $`N`$, and every $`s\in\mathbb C`$, if $`\Re s>\tfrac12`$ and either $`\chi`$ is nonprincipal or $`s\ne1`$, then $`L(s,\chi)\ne0`$.

## Proof

Write $`L(s,\eta)`$ for the meromorphic continuation from $`\Re s>1`$ of $`\sum_{n\ge1}\eta(n)n^{-s}`$, where $`\eta(n)`$ is the value of the character on the residue class of $`n`$. This is denoted by $`L(\eta,s)`$ in [Definition A.723](../definitions/grh_dirichlet_l_nonvanishing_right_of_half.md). With the character convention in the statement of [Lemma A.1](grh_quad_twist_apply.md), the principal character is $`1`$ on units and $`0`$ on nonunits. At modulus $`1`$ the unit group is trivial, so the principal character is $`1`$ on every integer. Its series is $`\sum_{n\ge1}n^{-s}`$, whose continuation is the Riemann zeta function. (Note: NIST Digital Library of Mathematical Functions, [§ 25.15](https://dlmf.nist.gov/25.15) for the Dirichlet series and its continuation, [§ 27.8](https://dlmf.nist.gov/27.8) for characters at moduli greater than $`1`$, and [§ 25.2](https://dlmf.nist.gov/25.2) for the zeta series and its continuation.)

Let $`q\ge1`$ and suppose that $`L(\rho,\chi)=0`$ for a Dirichlet character $`\chi`$ modulo $`q`$, where $`r=\Re\rho>\tfrac12`$ and either $`\chi`$ is nonprincipal or $`\rho\ne1`$. Put

```math
t=\min(r,1),\qquad \varepsilon=\frac{t-\tfrac12}{51},\qquad \beta=\tfrac12+8\varepsilon.
```

Then $`0<\varepsilon\le1/102<1/100`$ and $`\tfrac12<\beta<t\le r`$.

Set $`M=18480q`$ and let $`\chi_M`$ be the lift of $`\chi`$ to modulus $`M`$ as defined in the statement of [Lemma A.1](grh_quad_twist_apply.md). Let $`S`$ be the set of primes dividing $`M`$ that do not divide $`q`$. By the Chinese remainder theorem, each unit class modulo $`q`$ has a representative congruent to $`1`$ modulo every $`p\in S`$. That representative is coprime to $`M`$, so reduction on units is surjective. The definition of the lift then gives that $`\chi_M`$ is principal exactly when $`\chi`$ is principal. This includes $`q=1`$, whose unit group is trivial.

For every positive integer $`n`$, the lift gives $`\chi_M(n)=\chi(n)`$ if no $`p\in S`$ divides $`n`$, and $`\chi_M(n)=0`$ otherwise. For $`\Re s>1`$, both Dirichlet series converge absolutely because the characters take root-of-unity values on the finite unit groups and vanish on nonunits. For $`T\subseteq S`$, put $`m_T=\prod_{p\in T}p`$. Complete multiplicativity and the complex-power convention $`n^s=\exp(s\log n)`$ for positive integers $`n`$ give

```math
\sum_{m_T\mid n}\chi(n)n^{-s}
=\chi(m_T)m_T^{-s}L(s,\chi).
```

Inclusion–exclusion gives

```math
L(s,\chi_M)=L(s,\chi)\prod_{p\in S}\bigl(1-\chi(p)p^{-s}\bigr).
```

Write $`\widetilde L(\eta,s)=L^{\mathrm{ent}}(\eta,s)`$ as in [Definition A.76](../definitions/grh_entire_l.md). The two characters are either both principal or both nonprincipal. In the nonprincipal case their regularizations agree with their Dirichlet $`L`$-functions. In the principal case we multiply both sides of the preceding equality by $`s-1`$. Thus, for $`\Re s>1`$,

```math
\widetilde L(\chi_M,s)=\widetilde L(\chi,s)\prod_{p\in S}\bigl(1-\chi(p)p^{-s}\bigr).
```

Each Euler factor is entire since $`p^{-s}=\exp(-s\log p)`$, and both regularized functions are entire by [Analyticity of the modified Dirichlet L-function](grh_analytic_at_entire_l.md). The identity theorem extends the equality to $`\mathbb C`$. At $`\rho`$, the regularization gives $`\widetilde L(\chi,\rho)=0`$. It equals $`L(\rho,\chi)`$ in the nonprincipal case and $`(\rho-1)L(\rho,\chi)`$ in the principal case, where $`\rho\ne1`$. It follows that $`\widetilde L(\chi_M,\rho)=0`$.

Put $`H=M/2=9240q`$ and let $`a`$ be the class of $`H-1`$ modulo $`M`$. Since $`(H-1)^2-1=M(4620q-1)`$, we have $`a^2=1`$, so $`a`$ is a unit. For each prime $`d`$ in the class $`a`$, we have $`d+1\equiv H\pmod M`$. Thus $`M\mid2(d+1)`$ and $`M\nmid d+1`$, since $`2H=M`$ and $`0<H<M`$. Together with $`18480\mid M`$ and the primality of $`d`$, these conditions give a parameter record $`P=(M,d)`$ as in [Definition A.363](../definitions/grh_parameters_2.md). Since $`16\mid M`$ and $`M\mid2(d+1)`$, we have $`8\mid d+1`$, hence $`d\equiv7\pmod8`$. [Lemma A.366](grh_coprime_n1_d.md) at $`0`$ gives $`\gcd(N_1(P,0),d)=1`$. By [Definition A.365](../definitions/grh_parameters_n1.md), $`N_1(P,0)=243M`$, so $`\gcd(M,d)=1`$.

For each such $`d`$, apply [Lemma A.721](grh_eventually_prime_error_le_rpow.md) to $`P=(M,d)`$, using $`0<\varepsilon/6`$ and $`\varepsilon<1/100`$. Writing $`R_{d,M}(x)`$ for the prime error function, we obtain, for all sufficiently large real $`x`$,

```math
R_{d,M}(x)\le x^{8\varepsilon-\tfrac12}=x^{\beta-1}.
```

For $`x>0`$, the difference of the two weighted sums in [Lemma A.706](grh_entire_l_ne_zero_of_prime_error_le.md) gives the weight $`1/n-1/x`$ used in [Lemma A.721](grh_eventually_prime_error_le_rpow.md). The logarithm terms coincide. Both formulas use the same normalized logarithmic-derivative difference for the same twist and regularization, with the same $`-1`$ correction, as in [Definition A.701](../definitions/grh_log_deriv_mean.md). Thus both formulas give the same $`R_{d,M}(x)`$ in the required range, with the prime error as in [Definition A.703](../definitions/grh_prime_error.md). For each $`d`$, take its threshold at least $`1`$.

Now $`M>0`$, $`a`$ is a unit, $`\tfrac12<\beta<\Re\rho`$, and each prime in the class $`a`$ satisfies the congruence, coprimality, and eventual bound requirements. Apply [Lemma A.706](grh_entire_l_ne_zero_of_prime_error_le.md) at $`\rho`$ to $`\chi_M`$. Its $`L^*(\rho,\chi_M)`$ equals $`\widetilde L(\chi_M,\rho)`$ by [Definition A.76](../definitions/grh_entire_l.md), since the two definitions agree in each branch, including the value at $`1`$ for a principal character. The criterion gives $`\widetilde L(\chi_M,\rho)\ne0`$, a contradiction.

*Terminology from the literature used in this result:* the statements of the Riemann hypothesis and of the generalized Riemann hypothesis for Dirichlet $`L`$-functions, with the standard continuation facts for Dirichlet $`L`$-functions [Davenport, *Multiplicative Number Theory*, §8, (e'), p. 60; §20, p. 124]. The proof assumes neither hypothesis.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean#L174-L190)

```lean
/-- The generalised Riemann hypothesis for Dirichlet L-functions, in half-plane form: for every
N ≥ 1 and every Dirichlet character χ mod N, L(s, χ) ≠ 0 when Re s > 1/2, the pole s = 1 of the
principal character excepted.

No Dirichlet L-function vanishes in Re s > 1/2. -/
lemma New.grh : DirichletLNonvanishingRightOfHalf := fun q _ χ ρ hρ pole zero ↦ by
  -- `51` gives `ε < 1 / 100` and `8 ε + 1 / 2 < re ρ`
  set ε := (ρ.re ⊓ 1 - 2⁻¹) / 51
  -- pass to the modulus `N₀ = 18480 q` and the class `N₀ / 2 - 1`, whose square is `1`
  have induced : entireL (χ.changeLevel (dvd_mul_left q 18480)) ρ = 0 := by
    rw [entireL]
    grind [LFunction_changeLevel, changeLevel_eq_one_iff]
  refine entireL_ne_zero_of_primeError_le (β := 8 * ε + 2⁻¹) (by grind)
    (.of_mul_eq_one (9240 * q - 1) (by grind [natCast_self (18480 * q)]) :
    IsUnit (9240 * q - 1 : ZMod (_ * q))) (fun d h ↦ ?_) ρ (by grind) _ induced
  -- each prime `d` of the class gives parameters, and `eventually_primeError_le_rpow` is the bound
  -- that is asked for
  let P := mk _ d ⟨q, rfl⟩ d.2 (by
    simp [← natCast_eq_zero_iff, h]; norm_cast; simp [↓natCast_eq_zero_iff, ← mul_assoc,
      mul_dvd_mul_iff_right])
  exact ⟨⟨P.instHeegD.2, (P.coprime_N₁_d 0).coprime_mul_right⟩,
    eventually_primeError_le_rpow P (by grind)⟩
```
