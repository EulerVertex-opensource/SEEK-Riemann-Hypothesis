---
type: theorem
title: "Estimate A (the residue sum inequality (A))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §3, statement 1, display (A), p. 33; §I.6, Estimate A, (I.30), p. 17"
depends_on: [main_inequality_m, mean_excess_equals_residue_sum]
uses_definitions: [residue_sum_r_qd]
tags: [part-ii, estimate-a]
---

# Estimate A (the residue sum inequality (A))

At each $x$ of the intervals of (M), with its primes $q,d$, there are positive integers $m,k,n$ depending on $x$, with $m=x^{1/2+O(\varepsilon)}$, $k=x^{9/2+O(\varepsilon)}$, $n=x^{2+O(\varepsilon)}$ (exactly $m\asymp x^{1/2-\varepsilon/16}$, $k\asymp x^{9/2+10\varepsilon}$, $n\asymp x^{2+8\varepsilon}$), such that

$$
R_{q,d}(x)\le C_\varepsilon x^{C\varepsilon}\left(\frac{x}{m}+\frac{xm}{k}+m+\frac{k}{n^2}\right)\le x^{1/2+C'\varepsilon},
$$

with $C$ absolute and $C_\varepsilon$ depending only on $\varepsilon$, for $x\ge x_0(\varepsilon)$.

## Proof

Transcribed from the source (the passage that gives the argument):

With (M), this gives $R_{q,d}(x)\le\mathcal E/B+O_\varepsilon(1+\log x)$, proving (A). Only an upper bound follows. In the finite example the changes of distinguished weight and argument are both zero, so before estimation (II.36) is the numerical split of the mean excess into $-2.703354$ and $0.148847$. \[6, 11\]
