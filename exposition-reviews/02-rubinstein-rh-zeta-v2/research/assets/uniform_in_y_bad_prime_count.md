---
type: lemma
title: "Few primes of P have a large short sum at some y (Step 3 of III.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, Step 3, p. 63"
depends_on: [mean_square_over_auxiliary_primes]
uses_definitions: [admissible_prime_set_p]
tags: [part-iii, estimate-b]
---

# Few primes of P have a large short sum at some y (Step 3 of III.1)

Let $(m_0,a_0,U)$ be admissible and $|\kappa|\le1$. The number of $q\in P$ for which $|S(y,q,\kappa)|>\frac12y^{1/2+\tau}$ for some $y\in[Y,Y^A]$ is at most $C_\tau Y^{-\tau}|P|$.

## Proof

Transcribed from the source:

*Proof.* As a function of $y$, $S$ is continuous and piecewise linear, with derivative $D(y)=\sum_{y<n\le Z}\Lambda(n)\kappa(n)(\frac nq)/n$. The point is that $y\,D(y)=S(y,q,\kappa_y)$, where $\kappa_y$ is $\kappa$ restricted to $n>y$. So (III.12), which is uniform in $\kappa$, gives also $\sum_q|D(y)|^2\le C\log y\,|P|/y$. On a block $I=[W,\min(2W,Y^A)]$ with $Y\le W$, by the Cauchy--Schwarz inequality, $|S(y)|^2\le2|S(W)|^2+2W\int_I|D|^2$, so $\sum_q\max_{y\in I}|S(y)|^2\le CW\log W\,|P|$. By Chebyshev's inequality the number of $q$ with $\max|S|>\frac12W^{1/2+\tau}$ on the block is at most $CW^{-2\tau}\log W\,|P|\le(C/\tau)W^{-\tau}|P|$. Sum over the blocks $W=2^iY$. 
