---
type: lemma
title: "The quadratic character is one at every prime divisor of $N_1(s)$"
status: draft
source:
  kind: note
depends_on: [grh_dvd_norm_c0, grh_chi_k_eq_legendre_sym]
uses_definitions: [grh_parameters_n1, grh_chi_k_2, grh_prime_seven_mod_eight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.chiK_eq_one_of_dvd"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "55-58"
  statement_hash: "33221833617c"
  proof_hash: "4db80681cbe4"
---

## Statement

Let $`P`$ consist of natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$ set $`N_1(s)=N_0\,3^{c(s)}2^s`$, where $`c(0)=5`$ and $`c(s)=\lfloor\log_3 s\rfloor+5`$ for $`s\ge 1`$. Let $`\chi_K`$ be the integer-valued Dirichlet character modulo $`d`$ given by the Legendre symbol $`(\cdot/d)`$. For all $`p,s\in\mathbb N`$, if $`p`$ is prime and $`p\mid N_1(s)`$, then $`\chi_K(\overline p)=1`$, where $`\overline p`$ is the residue class of $`p`$ modulo $`d`$.

## Proof

Fix $`p,s`$ with $`p`$ prime and $`p\mid N_1(s)`$. By the parameter hypotheses, $`d`$ is a prime congruent to $`7`$ modulo $`8`$, so $`d`$ is odd and $`4\mid d+1`$. By [the divisibility](grh_dvd_norm_c0.md) of $`(d+1)/4`$ by every prime divisor of $`N_1(s)`$, $`p\mid\lfloor(d+1)/4\rfloor`$. Since division by $`4`$ is exact here, there is a natural number $`k`$ with $`d+1=4pk`$. We have $`k\ge 1`$ because $`d+1>0`$. Put $`q=4p-1`$. Since $`p\ge 2`$, $`q`$ is positive and odd, and $`d=4p(k-1)+q`$ with $`0\le q<4p`$. Thus the remainder of $`d`$ modulo $`4p`$ is $`q`$.

Write $`J(a,b)`$ for the Jacobi symbol. By the agreement of $`\chi_K`$ with the Legendre symbol, $`\chi_K(\overline p)`$ equals the Legendre symbol $`(p/d)`$, which equals $`J(p,d)`$ because $`d`$ is prime. Reducing the denominator modulo $`4p`$ gives $`J(p,d)=J(p,q)`$. Since $`q`$ is odd, $`J(p,q)=J(4p,q)`$, as the factor $`4`$ is a square coprime to $`q`$. Now $`4p=q+1`$, so reducing the numerator modulo $`q`$ gives $`J(4p,q)=J(1,q)`$. The latter equals $`1`$, proving the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L55-L58)

```lean
/-- Every prime p dividing N₁ = 3^c 2^s N₀ has χ_K(p) = (p/d) = 1, so it splits in K = ℚ(√−d). -/
lemma chiK_eq_one_of_dvd {s} (hp : p.Prime) (h : p ∣ P.N₁ s) : chiK P.d p = 1 := by
  rw [chiK_eq_legendreSym, legendreSym.to_jacobiSym, mod_right', (Nat.mod_eq_sub_iff one_pos _).2,
    ← one_left (4 * p - 1), ← mod_left' (Int.add_emod_right 1 _)] <;>
    grind [hp.pos, Nat.mul_dvd_of_dvd_div, dvd_norm_c₀, =_ div_four_left, PrimeSevenModEight]
```
