---
type: proposition
title: "Proposition Le19"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Proposition Le19, p. 241–242"
depends_on: [lemniscate_le18_divisibility_at_inert_primes, lemniscate_le4_taylor_coefficients, lemniscate_le9_size_through_a_period]
uses_definitions: [lemniscate_taylor_coefficients_a_n]
tags: [part-iii, lemniscate, illustration]
---

# Proposition Le19

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*For every $n\equiv1\bmod4$, and every constant $1<C_0<\sqrt5$,*
$$
\sum_{p\equiv3\,(4)}\Big\lfloor\frac{n\,p}{p^2-1}\Big\rfloor\log p\ +\ \frac{n-1}2\,\log2\ \le\ \log|A_n|
\ =\ \log n!-(n+1)\log\frac{\varpi}{\sqrt2}+\log4+O(C_0^{-n}). \tag{III.422}
$$
 *Consequently $\displaystyle\sum_{p\le n,\ p\equiv3\,(4)}\frac{\log p}{p}\le\log n+O(1)$.*

## Proof

Transcribed from the source:

*Proof.* By Lemma Le4 (ii), $A_n$ is a nonzero integer divisible by $2^{(n-1)/2}$, and by (III.420) by $p^{\lfloor np/(p^2-1)\rfloor}$ for each inert $p$. This is an application of the principle (I.6) of §I.3: a nonzero integer is at least as large as the product of the prime powers that divide it. The equality is Theorem Le9. For the last statement use $\lfloor np/(p^2-1)\rfloor\ge n/p-1$, the terms with $p>n$ being $\ge0$; then $\sum_{p\le n}\log p\le\pi(n)\log n=O(n)$ by Chebyshev's bound (C4), and $\log n!\le n\log n$. 
