---
type: lemma
title: "Expansion of the residue sum into four twisted sums"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §3, (II.9), p. 33"
uses_definitions: [residue_sum_r_qd, twisted_prime_sum_g_chi, smoothed_prime_sum_g]
tags: [part-ii, analytic, characters]
---

# Expansion of the residue sum into four twisted sums

For distinct odd primes $q,d$ and $\eta=\chi_q\chi_d$,

$$
R_{q,d}(x)=G(x)+G_{\chi_q}(x)-G_{\chi_d}(x)-G_\eta(x).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

For distinct odd primes $q,d$ write $\eta=\chi_q\chi_d$ for the pointwise product. Consider the single prime sum
$$
S_{q,d}(x)=\sum_{r\le x}\Lambda(r)(1+\chi_q(r))(1-\chi_d(r))(x/r-1). \tag{II.8}
$$
 Away from $q,d$, the coefficient of $\Lambda(r)$ before smoothing is $4$ if $r$ is a square modulo $q$ and a nonsquare modulo $d$, and zero otherwise. The exact identity obtained by expanding the two factors is
 $$
 \begin{aligned}
 R_{q,d}(x)&=S_{q,d}(x)-x\log x+(1+\gamma+c_{\chi_q}-c_{\chi_d}-c_\eta)x\\
 &=G(x)+G_{\chi_q}(x)-G_{\chi_d}(x)-G_\eta(x).
 \end{aligned}
 $$
  *(equations (II.9))* Thus a one-sided bound for $R_{q,d}$ and absolute bounds for three quadratic character sums suffice.
