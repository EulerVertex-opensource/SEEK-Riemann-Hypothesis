---
type: lemma
title: "One-sided criterion for zeros of zeta (all large x)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §I.1, Lemma (one-sided criterion), p. 6"
depends_on: [mellin_transform_of_g]
uses_definitions: [smoothed_prime_sum_g]
tags: [part-i, analytic, zeros]
---

# One-sided criterion for zeros of zeta (all large x)

Let $0<\theta<1$. If $G(x)\le x^\theta$ for all large $x$, then $\zeta(s)\ne0$ for $\operatorname{Re}s>\theta$.

## Proof

Transcribed from the source:

*Proof.* The integral $H(s)=\int_1^\infty\big(x^\theta-G(x)\big)x^{-s-1}dx$ equals $1/(s-\theta)-F(s)$, and its integrand is nonnegative for large $x$. Landau's theorem says that a Mellin transform of an eventually nonnegative function has a singularity at the real point of its abscissa of convergence. But by (I.3) the function $H$ is regular at every real $s>\theta$: the only real singularities of $F$ in $s>0$ would come from real zeros of $\zeta$ in $(0,1)$, and there are none. Hence the abscissa is at most $\theta$, the integral converges for $\operatorname{Re}s>\theta$, and $F$ is holomorphic there. A zero of $\zeta$ in that half-plane would be a pole of $F$.
