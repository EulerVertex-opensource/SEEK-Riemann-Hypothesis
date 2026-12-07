---
type: definition
definition_kind: assumption
title: "Assumption (inputs (o), (a)–(e) for the row-by-row comparison)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Row by row: why only the first row survives', (III.66)–(III.68), pp. 80–81"
depends_on: [cm_field_e, lift_eigenvalue_hypotheses_e1_e7]
tags: [part-iii, size, assumption, quoted]
---

# Assumption (inputs (o), (a)–(e) for the row-by-row comparison)

Taken from the source, not proved in the paper. Parameters: $a>0$ and $\mathrm{rd}_E\ge1$ (the root discriminant of $E$), with $a\,\mathrm{rd}_E\ge1$; $m\ge1$ the number of lifts; $k\ge2$ and $t$ the integers of (E1)–(E7). $A_\rho^+$ is the positive-signature Young diagram (partition) of (E1) at the place $\rho$, and $H(A_\rho^+)$ is its hook product, as in "The hook product" of §III.4. Fix a step $1\le j\le m$ and a weight place $\rho$; $k\ge2$, $t$ as in (E1)–(E7); $w$ the weight shift, $u_i$ ($i\le k$), $v_i$ ($i<k$) weight parameters; $\Delta$ the width of the weight interval; $B$ a bound for the kernel degrees beyond the first $k$; $L_a=\log(a\,\mathrm{rd}_E)$. Put $\varsigma=\frac{k+(2j-1)(t+1)}2$, $W=w-\varsigma$, $\delta=(j-1)t$, $x_i=u_i-\frac{k+1-2i}2$, $y_i=v_i-\frac{k-2i}2$.

- (o) The column degrees of the kernel polynomial in the block at $\rho$ are the degrees $\nu_i$ to which the block estimate is applied.
- (a) $W\ge0$, $\nu_i=W+x_i$ ($i\le k$), and $k-1$ rows of $A_\rho^+$ have lengths $R_i=W+y_i+\delta$ ($i<k$).
- (b) Strict interlacing $u_i>v_i>u_{i+1}$.
- (c) $\nu_i,R_i$ are nonnegative integers; $k$ even, $t$ odd, $w$ an integer.
- (d) Ordinary place: $x_1\le\Delta$, $x_k\ge0$. Distinguished place $\mathfrak t$: $x_1=a_{\mathfrak t}$, $x_k=-b_{\mathfrak t}$, $y_{k-1}\ge0$, $y_1\le\Delta$ ($a_{\mathfrak t},b_{\mathfrak t}\ge0$).
- (e) The sum of the other kernel degrees is $\le B\le a\,\mathrm{rd}_E$; $w+\Delta\le a\,\mathrm{rd}_E$ (ordinary), $w+a_{\mathfrak t}\le a\,\mathrm{rd}_E$ (distinguished).
