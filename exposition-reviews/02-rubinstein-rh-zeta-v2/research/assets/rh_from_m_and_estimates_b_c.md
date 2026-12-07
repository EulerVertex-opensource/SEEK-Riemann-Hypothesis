---
type: theorem
title: "The Riemann hypothesis follows from (M) and Estimates B and C"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §3 'Conclusion', p. 34; §I.6 'Conclusion', p. 18; logical skeleton (I.1)"
depends_on: [estimate_a, estimate_b, estimate_c, residue_sum_expansion_identity, one_sided_criterion_on_intervals, main_inequality_m]
uses_definitions: [residue_sum_r_qd, smoothed_prime_sum_g]
tags: [part-ii, main-chain]
---

# The Riemann hypothesis follows from (M) and Estimates B and C

Assume [the main inequality (M)](./main_inequality_m.md). Then every nontrivial zero of $\zeta(s)$ has real part $\frac12$.

## Proof

Transcribed from the source (the passage that gives the argument):

**The reduction.** Fix $0<\varepsilon<1/52$. By Theorems III.1.1 and III.2.1 of Part III, for every large $Y$ there are primes $q\equiv3\bmod8$, $d\equiv7\bmod16$ with $q\mid d+1$ for which statement 2 below (Estimate B) and formula (II.33) (Estimate C) hold for $Y\le x\le Y^{3/2}$. Statement 1 (Estimate A) is then deduced in sections 4 and 5 from [the main inequality (M)](./main_inequality_m.md), which is quoted, together with Estimates B and C. The argument of sections 4 and 5 is for one $x$ at a time, and uses (M), Estimate B and Estimate C at that $x$ for the same $q$, $d$, $n$. So nothing in it changes if the pair depends on $x$. In the source, and in Hypothesis (H12) of Part III, §III.11, the intervals are $[Z,Z^{3/2}]$ with $Z$ arbitrarily large, and the pair used at $x$ is chosen at a scale $Y$ with $x^{1/J}\le Y\le x$, where $J\ge1$ depends on $\varepsilon$ only; $Y$ need not be the left end $Z$, and the pair may depend on $x$. For a pair given by Theorem III.1.1 with $A=J$ at the scale $Y$, Estimates B and C hold at every $x$ with $Y\le x\le Y^J$; that the construction is made at $x$ with such a pair is part of (H12). Part III, §III.11, §7 states exactly what is needed, as (H12), and repeats the deduction with it (Corollary M11).

**1.The residue sum.** There are positive integers $m,k,n$ depending on $x$ such that
$$
R_{q,d}(x)\le C_\varepsilon x^{C\varepsilon}
\left(\frac{x}{m}+\frac{xm}{k}+m+\frac{k}{n^2}\right). \tag{A}
$$
 Here $C$ is absolute and $C_\varepsilon$ depends only on $\varepsilon$. The orders are $m=x^{1/2+O(\varepsilon)}$, $k=x^{9/2+O(\varepsilon)}$, $n=x^{2+O(\varepsilon)}$. Sections 4 and 5 derive this from (M).

**2.The three twists.** For $\chi=\chi_q,\chi_d,\eta$ the selection gives $|G_\chi(x)|\le x^{1/2+\varepsilon}$. To see what is estimated, put $\Psi_\chi(t)=\sum_{r\le t}\Lambda(r)\chi(r)$. Partial summation and $\sum_{r\ge1}\Lambda(r)\chi(r)/r=-c_\chi$ give
$$
G_\chi(x)=-x\int_x^\infty \Psi_\chi(t)\,\frac{dt}{t^2}. \tag{II.10}
$$
 The convergence here follows from the prime number theorem for a fixed nonprincipal character. The proof bounds the proportion of bad choices by mean-square estimates, first in $q$, then in $d$ for each good $q$. This gives a common pair on the whole interval. It is given in Part III, §III.1, with the exponent $\frac12+\frac\varepsilon2$; the Lean proof is in \[9, 10, 29\].

**Conclusion.** The terms $x/m$ and $m$ balance at $\sqrt{x}$. With the stated orders, $k/n^2=x^{1/2+O(\varepsilon)}$ and $xm/k$ is smaller. By the identity above, $G(x)\le C'_\varepsilon x^{1/2+C'\varepsilon}$ on these intervals, with an absolute $C'$. Given $1/2<\theta<1$, choose $\varepsilon$ so that $1/2+C'\varepsilon<\theta$. On all sufficiently large selected intervals $G(x)\le x^\theta$. Section 1 excludes every zero to the right of $\theta$. Letting $\theta$ decrease to $1/2$ and using the symmetry $\rho\mapsto1-\rho$ from the functional equation proves RH from (M) and Estimates B and C. \[1, 6, 12\]
