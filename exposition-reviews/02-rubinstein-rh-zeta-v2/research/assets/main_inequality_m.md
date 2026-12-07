---
type: conjecture
title: "The main inequality (M)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §4.3, display (M), p. 37; §I.5, display (M), p. 16"
uses_definitions: [weighted_prime_sum_and_main_term, prime_power_table, auxiliary_prime_pair]
tags: [part-ii, main-inequality, quoted]
---

# The main inequality (M)

Let $\varepsilon>0$ be small. There are intervals $[Z,Z^{3/2}]$ with $Z$ arbitrarily large such that at every $x$ in them there are an admissible pair $q,d$ attached to $x$ (for which Estimates B and C hold at $x$), and data as in the definition of $P_{u,t,j}$, $M_{u,t,j}$, with $\delta\ge x^{-\varepsilon}$, $|T|/n\ge x^{-\varepsilon/8}/2$, $m=x^{1/2+O(\varepsilon)}$, $k=x^{9/2+O(\varepsilon)}$, and an upper error $\mathcal E\ge0$, such that with $B=|T|mb\delta/2$,

$$
\frac1n\sum_{u\in H}\sum_{t\in T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le\mathcal E,\qquad
\frac{\mathcal E}{B}\le x^{C\varepsilon}
\left(\frac{x}{m}+\frac{xm}{k}+m+\frac{k}{n^2}\right),
$$

for $x\ge x_0(\varepsilon)$, with $C$ absolute and $C$, $x_0(\varepsilon)$ independent of $x,Y,q,d$.

## Motivation

The paper quotes (M) from the Lean development of Alpöge; it is not proved there ("(M) itself is not proved here"). It compares integral divisibility of derivatives of iterated theta lifts at inert primes with their complex size. Part III, §III.11 reduces it to Hypotheses (H0)–(H12) (Theorem M and Corollary M11). Together with Estimates B and C it implies the Riemann hypothesis (Part II, §3–5).
