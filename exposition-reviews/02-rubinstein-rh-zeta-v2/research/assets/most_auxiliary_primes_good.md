---
type: lemma
title: "Most primes of P are good (Step 6 of III.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, Steps 5–6, (III.18)–(III.19), pp. 64–65"
depends_on: [uniform_in_y_bad_prime_count, tail_of_log_derivative_series, zero_density_near_one_q3, quadratic_character_sums_over_p]
uses_definitions: [admissible_prime_set_p, twisted_prime_sum_g_chi]
tags: [part-iii, estimate-b]
---

# Most primes of P are good (Step 6 of III.1)

Let $(m_0,a_0,U)$ be admissible, let $1\le F\le U^{1/2}$ with $\log(FU)\le Y^{\varepsilon/4}$, and let $\Xi$ be a set of at most $R$ primitive characters of conductor at most $F$. Then $P$ is not empty, and for all $q\in P$ outside a set of at most $\frac12|P|$ elements (for $Y$ large in terms of $R$), every $\xi\in\Xi$ has: $\chi=\xi\chi_q$ is primitive and nontrivial of conductor at most $FU$; $L(s,\chi)\ne0$ for $\operatorname{Re}s>1-\frac1{400}$, $|\operatorname{Im}s|\le FU$; and $|G_\chi(y)|\le y^{1/2+\tau}$ for $Y\le y\le Y^A$.

## Proof

Transcribed from the source:

*Proof.* Since $q>U^{1/2}\ge F$, the prime $q$ does not divide the conductor of $\xi$, so $\xi\chi_q$ is primitive, and $q$ is determined by it. Hence by (Q3) the number of $q\in P$ for which some primitive character of the form $\xi'\chi_q$, with $\xi'$ of conductor at most $F$, has a zero in the box of height $FU$ is at most $C(FU)^{1/4}\le CU^{3/8}$, which is at most $\frac14U^{9/10}\le\frac14|P|$. By Step 3 with $\kappa=\xi$, used for each $\xi\in\Xi$, the number of $q$ with $|S(y,q,\xi)|>\frac12y^{1/2+\tau}$ for some $y$ and some $\xi$ is at most $RC_\tau Y^{-\tau}|P|\le\frac14|P|$. For the remaining $q$, (III.18) and consequence (a) of Step 4 with $Q=FU$ give $|G_\chi(y)|\le\frac12y^{1/2+\tau}+Y^\varepsilon\le y^{1/2+\tau}$. 
