---
type: lemma
title: "Valuation of an algebraic integer whose product with its conjugate is a prime times a coprime factor"
status: draft
source:
  kind: note
depends_on: [grh_int_valuation_p, grh_not_dvd_n1_mul_d_of_mod_eq_one, grh_star_mem_iff]
uses_definitions: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.intValuation_eq_of_mul_star"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "170-172"
  statement_hash: "94890c888102"
  proof_hash: "5a0751a651b5"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) consisting of natural numbers $`N_0,d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`N_1=N_1(P,s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Let $`E=E(P,s)`$ be the cyclotomic extension of $`\mathbb Q(i\sqrt d)`$ obtained by adjoining a primitive $`N_1`$-th root of unity. Write $`\mathcal O_E`$ for its ring of integers and $`\bar a`$ for CM complex conjugation.

Let $`p\in\mathbb N`$ be prime and let $`w`$ be a finite place of $`E`$, with corresponding nonzero prime ideal $`\mathfrak p_w\subseteq\mathcal O_E`$. Assume $`p\equiv 1\pmod{N_1d}`$ and that the image of $`p`$ in $`\mathcal O_E`$ lies in $`\mathfrak p_w`$. For every $`a\in\mathcal O_E`$, if there exists $`c\in\mathbb N`$ with $`a\bar a=pc`$ in $`\mathcal O_E`$ and $`\gcd(p,c)=1`$, and if $`a\in\mathfrak p_w`$, then

```math
\lvert a\rvert_w=\exp(-1).
```

Here $`\lvert\cdot\rvert_w`$ is the multiplicative $`w`$-adic valuation on $`\mathcal O_E`$, and $`\exp(k)`$ denotes the element of the multiplicative value group $`\mathbb Z^{\times 0}`$ with exponent $`k`$, with an absorbing zero adjoined to the group. Thus $`\exp(-1)`$ corresponds to additive order $`1`$ at $`w`$.

## Proof

Choose a witness $`c`$ with $`a\bar a=pc`$ and $`\gcd(p,c)=1`$. The congruence gives $`p\nmid N_1d`$ by [non-divisibility for a prime congruent to one modulo](grh_not_dvd_n1_mul_d_of_mod_eq_one.md) $`N_1d`$. Together with $`p\in\mathfrak p_w`$, this gives $`\lvert p\rvert_w=\exp(-1)`$ by [the valuation of a prime away](grh_int_valuation_p.md) from $`N_1d`$.

Since $`p`$ is prime and $`\gcd(p,c)=1`$, we have $`p\nmid c`$. The criterion for natural numbers in a prime ideal above $`p`$ applies because the image of $`p`$ lies in $`\mathfrak p_w`$, so the image of $`c`$ lies outside $`\mathfrak p_w`$. Also, under the congruence, the condition that $`w`$ lies above $`p`$, and the hypothesis on $`a\bar a`$, the fact that [a finite place above](grh_star_mem_iff.md) $`p`$ contains exactly one of $`a`$ and $`\bar a`$ gives $`\bar a\in\mathfrak p_w`$ if and only if $`a\notin\mathfrak p_w`$. As $`a\in\mathfrak p_w`$, its conjugate lies outside $`\mathfrak p_w`$.

For an element $`x\in\mathcal O_E`$, $`\lvert x\rvert_w=1`$ if and only if $`x\notin\mathfrak p_w`$. This gives $`\lvert c\rvert_w=\lvert\bar a\rvert_w=1`$. Applying multiplicativity to $`a\bar a=pc`$ now yields

```math
\lvert a\rvert_w=\lvert a\rvert_w\lvert\bar a\rvert_w=\lvert a\bar a\rvert_w=\lvert pc\rvert_w=\lvert p\rvert_w\lvert c\rvert_w=\exp(-1).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L170-L172)

```lean
/-- Let p ≡ 1 mod N₁d be prime, w a place of E above p, and a ∈ O_E with aā = pc for a natural
number c prime to p. If a lies in w, then a has valuation exactly 1 at w. -/
lemma intValuation_eq_of_mul_star (k : a ∈ w.1) : w.intValuation a = .exp (-1) := by
  grind [intValuation_p, not_dvd_N₁_mul_d_of_modEq_one, intValuation_eq_one_iff, star_mem_iff,
    w.natCast_mem_iff_dvd, hp.1.coprime_iff_not_dvd, map_mul w.intValuation a (star a)]
```
