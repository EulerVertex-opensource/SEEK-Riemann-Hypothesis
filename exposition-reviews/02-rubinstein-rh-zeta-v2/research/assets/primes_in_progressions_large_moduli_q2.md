---
type: theorem
title: "Primes in progressions to large moduli (Q2)"
status: draft
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.1, cited theorem (Q2), (III.5), p. 61"
depends_on: [zero_free_region_exceptional_zero_q1]
tags: [part-iii, cited, primes-in-progressions, estimate-b]
---

# Primes in progressions to large moduli (Q2)

Cited in the source from Thorner and Zaman [TZ21, Corollary 1.4] (after Linnik and Gallagher [Gal70], [Bom87]).

There is an absolute $c_3>0$ such that for coprime $m\ge2$ and $b$, and $t\ge m^{12}$,

$$
\sum_{p\le t,\ p\equiv b\,(m)}\log p=\Lambda_b(t)\big(1+O(\kappa(t))\big),\qquad
\Lambda_b(t)=\frac1{\varphi(m)}\Big(t-\chi_1(b)\frac{t^{\beta_1}}{\beta_1}\Big),
$$

with $\kappa(t)=\exp(-c_3\log t/\log m)+\exp(-c_3(\log t)^{3/5}(\log\log t)^{-1/5})$. The term with $\chi_1$ is present only if the exceptional zero of (Q1) exists for the modulus $m$.
