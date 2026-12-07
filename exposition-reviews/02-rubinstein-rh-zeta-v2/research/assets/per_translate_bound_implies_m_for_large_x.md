---
type: lemma
title: "The per-translate bound (II.18) implies the main inequality (M), for x large"
status: deprecated
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "Part II, §4.3, (II.18)–(II.19), p. 37"
uses_definitions: [weighted_prime_sum_and_main_term]
tags: [part-ii, main-inequality]
---

# The per-translate bound (II.18) implies the main inequality (M), for x large

Let $x\ge x_0(\varepsilon)$, where $x_0(\varepsilon)$ is large enough that $x^\varepsilon\ge2$ (and as large as the threshold of (II.18) in the source). Suppose that for the data at the scale $x$ and every translate $u\in H$,

$$
\sum_{t\in T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le x^{(C_{\rm abs}+e_L+3)\varepsilon}\left[
h a(1+m^2/k)+m\left(2nmbx^\varepsilon+\frac{h_2kb x^\varepsilon}{n(n x^{-\varepsilon})}\right)\right],
$$

with $h=|T|$, $h_2=|T_2|=n\delta$, $a=xb$, and that $\delta\ge x^{-\varepsilon}$, $h/n\ge x^{-\varepsilon/8}/2$. Then (M) holds with $\mathcal E$ the right side and $C=C_{\rm abs}+e_L+6$.

## Proof

The right side does not depend on $u$, so the mean over $u$ has the same bound. Division by $B=hmb\delta/2$ bounds the three bracketed contributions by $\frac2\delta(\frac xm+\frac{xm}k)$, $\frac{4n}{h\delta}mx^\varepsilon$ and $2\frac nh\frac k{n^2}x^{2\varepsilon}$ (II.19); insert the density bounds; the resulting constants $2$, $8$, $4$ are absorbed in $x^{3\varepsilon}$ once $x^\varepsilon\ge2$ (source, §4.3).
