---
type: lemma
title: "Zero-free region as used, and zeros away from 0 (Steps 2–3 of III.2)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.2, Steps 2–3, (III.26)–(III.27), p. 67"
depends_on: [zero_free_region_z1, zeros_in_a_window_z2]
tags: [part-iii, estimate-c]
---

# Zero-free region as used, and zeros away from 0 (Steps 2–3 of III.2)

Let $c_0>0$, $c=\min(c_1,c_0)$, $\chi$ a character modulo $N$ and $\lambda\ge\max(1,\log N)$. If $\chi$ is real and nonprincipal suppose $L(\beta,\chi)\ne0$ for $1-c_0<\beta<1$. Then every zero with $\beta<1$ satisfies $\beta\le1-c/(\lambda+\log(|\gamma|+3))$. If moreover $\chi$ is primitive, a zero with $0<\beta<1$, $|\gamma|\le2$ has $\beta\ge c/(3\lambda)$, and for $T\ge1$

$$
\sum_{|\gamma|<T}\frac1{|\rho|}\le C_3(\lambda+\log T)^2,\qquad C_3=6C_1\Big(\frac9c+4\Big).
$$

## Proof

Transcribed from the source:

*Proof.* If not, $\beta>1-c_1/\log(N(|\gamma|+2))$, so by (Z1) $\chi$ is real and nonprincipal and $\rho=\beta$ is real. But then $\beta>1-c/(\lambda+\log3)\ge1-c_0$, since $c\le c_0$ and $\lambda\ge1$; this is against the assumption. 

*Proof.* Group the zeros by $i=\lfloor|\gamma|\rfloor$, $0\le i\le T$. By (Z2), applied to the two windows centred at $\pm i$, each group has at most $2C_1\log(N(i+2))\le6C_1(\lambda+\log T)$ zeros. For $i\le1$ (so $|\gamma|<2$) use $1/|\rho|\le1/\beta\le3\lambda/c$; for $i\ge2$ use $1/|\rho|\le1/i$. Since $\sum_{i\le T}1/i\le1+\log T$, the sum is at most $6C_1(\lambda+\log T)\big(6\lambda/c+1+\log T\big)$. 
