---
type: definition
title: "Definition (the residue sum R_{q,d})"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §3, (II.8)–(II.9), p. 33; §I.6(d), (I.29)"
depends_on: [smoothed_prime_sum_g, twisted_prime_sum_g_chi]
tags: [part-ii, analytic, characters]
---

# Definition (the residue sum R_{q,d})

For distinct odd primes $q,d$ write $\eta=\chi_q\chi_d$. Put

$$
S_{q,d}(x)=\sum_{r\le x}\Lambda(r)(1+\chi_q(r))(1-\chi_d(r))(x/r-1),
$$

$$
R_{q,d}(x)=S_{q,d}(x)-x\log x+(1+\gamma+c_{\chi_q}-c_{\chi_d}-c_\eta)x .
$$
