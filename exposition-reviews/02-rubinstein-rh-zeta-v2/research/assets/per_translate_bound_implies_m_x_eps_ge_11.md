---
type: lemma
title: "The per-translate bound (II.18) implies the main inequality (M), for x large"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §4.3, (II.18)–(II.19), p. 37"
uses_definitions: [weighted_prime_sum_and_main_term]
tags: [part-ii, main-inequality]
---

# The per-translate bound (II.18) implies the main inequality (M), for x large

Let $x\ge x_0(\varepsilon)$, as in the source; here $x_0(\varepsilon)$ is taken at least as large as the threshold of (II.18) in the source and large enough that $x^\varepsilon\ge 11$ (so that $8\le x^{7\varepsilon/8}$). Suppose that for the data at the scale $x$ and every translate $u\in H$,

$$
\sum_{t\in T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le x^{(C_{\rm abs}+e_L+3)\varepsilon}\left[
h a(1+m^2/k)+m\left(2nmbx^\varepsilon+\frac{h_2kb x^\varepsilon}{n(n x^{-\varepsilon})}\right)\right],
$$

with $h=|T|$, $h_2=|T_2|=n\delta$, $a=xb$, and that $\delta\ge x^{-\varepsilon}$, $h/n\ge x^{-\varepsilon/8}/2$. Then (M) holds with $\mathcal E$ the right side and $C=C_{\rm abs}+e_L+6$.

## Proof

Transcribed from the source (the passage that gives the argument):

**The main inequality (M).** At every $x$ of intervals $[Z,Z^{3/2}]$ with $Z$ arbitrarily large the source constructs the above data, for a pair $q,d$ attached to $x$ (Part III, §III.11, Hypothesis (H12)), with $\delta\ge x^{-\varepsilon}$, $|T|/n\ge x^{-\varepsilon/8}/2$, and an upper error $\mathcal E\ge0$. (Sets $T_2$, $T$ with these densities are constructed in Part III, §III.3. The rest of the data is quoted.) With $B=|T|mb\delta/2$ it proves
$$
\frac1n\sum_{u\in H}\sum_{t\in T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le\mathcal E,\qquad
\frac{\mathcal E}{B}\le x^{C\varepsilon}
\left(\frac{x}{m}+\frac{xm}{k}+m+\frac{k}{n^2}\right).          \tag{M}
$$
 Here $C$ is absolute, and the inequality is asserted for $x\ge x_0(\varepsilon)$. The first inequality compares integral divisibility with complex size. To check the powers in the second, put $h=|T|$, $h_2=|T_2|$ and $a=xb$. The source proves more than the mean: for its data at an admissible scale $x$ and every translate $u\in H$,
 $$
 \sum_{t\in T}\sum_{j=1}^m(P_{u,t,j}-M_{u,t,j})\le x^{(C_{\rm abs}+e_L+3)\varepsilon}\left[
 h a(1+m^2/k)+m\left(2nmbx^\varepsilon+
 \frac{h_2kb x^\varepsilon}{n(n x^{-\varepsilon})}\right)\right] \tag{II.18}
 $$
  for $x\ge x_0(\varepsilon)$, where $C_{\rm abs},e_L\ge0$ are constants of the source that do not depend on $x$ or $\varepsilon$ ($e_L=0$ on the route of the final theorem; the value of $C_{\rm abs}$ was not determined). This is the statement the final theorem uses. Part III, §III.11, Theorem M deduces this inequality from the Hypotheses (H0)--(H11) of that section, which are not proved in this paper, as soon as $x^\varepsilon\ge79(1+K)^2(1+C_H)(1+e_K)$ for the constants $K,C_H,e_K$ of the Hypotheses. The right side does not depend on $u$, so the mean over $u$ satisfies the same bound; call it $\mathcal E$. Division by $B=hmb\delta/2$ bounds the three bracketed contributions respectively by
                 $$
                 \frac2\delta\left(\frac{x}{m}+\frac{xm}{k}\right),\quad
                 \frac{4n}{h\delta}mx^\varepsilon,\quad
                 2\frac{n}{h}\frac{k}{n^2}x^{2\varepsilon}. \tag{II.19}
                 $$
                  Here $h_2=n\delta$. The bounds $\delta\ge x^{-\varepsilon}$ and $h/n\ge x^{-\varepsilon/8}/2$ give (M) with $C=C_{\rm abs}+e_L+6$. This computation explains why multiplicity matters. A cost incurred once yields $x/m$ after division, while the lattice comparison incurs a cost of order $m$ after division. Their balance occurs at $\sqrt{x}$. \[3, 5, 6\]
