---
type: lemma
title: "Lemma L6 (the prime sum as a sum over single primes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §4, Lemma L6, (III.122), p. 106"
uses_definitions: [prime_classes_and_gain_formulas, weighted_prime_sum_and_main_term]
tags: [part-iii, prime-sum]
---

# Lemma L6 (the prime sum as a sum over single primes)

For any positive weights,

$$
P_{u,t,j}=\sum_{p\ \mathtt{signal}\text{ or }\mathtt{inertClass}}2\log p\ V_\infty(j,t,p)+\log d\sum_{i\ge1}\Big(\frac{a_t}{d^i}-\mathrm{wt}_j(\mathrm{cell}(d,t,i))\Big)_+ .
$$

## Proof

Transcribed from the source:

*Proof.* In (II.14) the coefficient of $p^i$ is $(1-\chi_d(p^i))\log p$. For $p\ne d$ it is $2\log p$ if $\chi_d(p)=-1$ and $i$ is odd, and $0$ otherwise. The row and the column of $p^i$ are those of (III.120). The prime $d$ gives the last term, with coefficient $\log d$ for every $i$. The primes $2$ and $q$ are absent, and split primes have coefficient $0$. 
