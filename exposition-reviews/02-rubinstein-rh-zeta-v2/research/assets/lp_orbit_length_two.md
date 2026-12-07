---
type: lemma
title: "The flow linear program for orbits of length two"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §5, 'Orbits of length two, proved here', (III.98), p. 92"
depends_on: [lp_weak_duality]
uses_definitions: [flow_linear_program, p_adic_weight_classes]
tags: [part-iii, divisibility, linear-programming]
---

# The flow linear program for orbits of length two

Let $d=2$. Then $\mathrm{maxFlow}(D)=\min(D_0,D_1,\frac{D_0+D_1}{\ell+1})$ and

$$
F(D)=\begin{cases}\rho(D_0+D_1),&D_1/\ell\le D_0\le\ell D_1,\\ \gamma D_0-(1-\gamma)D_1,&\ell D_1\le D_0,\\ \gamma D_1-(1-\gamma)D_0,&\ell D_0\le D_1,\end{cases}
$$

attained by duals satisfying the inequalities for all odd $i$. Moreover $F(D)\ge\sum_{h\ \mathrm{odd}}(D_0/\ell^h-D_1)_+$, with equality only for $D_1=0$.

## Proof

Transcribed from the source (the passage that gives the argument):

*Orbits of length two, proved here.* Let $d=2$. Then
$$
\mathrm{maxFlow}(D)=\min\Big(D_0,\,D_1,\,\frac{D_0+D_1}{\ell+1}\Big),\quad
F(D)=\begin{cases}\rho\,(D_0+D_1),&D_1/\ell\le D_0\le\ell D_1,\\
\gamma D_0-(1-\gamma)D_1,&\ell D_1\le D_0,\\ \gamma D_1-(1-\gamma)D_0,&\ell D_0\le D_1.\end{cases} \tag{III.98}
$$
 Indeed, in the first case $\psi=\big(\frac{\ell D_0-D_1}{\ell^2-1},\frac{\ell D_1-D_0}{\ell^2-1}\big)$ is a flow and $\sigma=(\frac1{\ell+1},\frac1{\ell+1})$ a dual, both of value $\frac{D_0+D_1}{\ell+1}$; in the second $\psi=(D_1,0)$ and $\sigma=(0,1)$, of value $D_1$; the third is symmetric. By (III.96) these are optimal. These duals satisfy the inequalities for all odd $i$. (Checked exactly on $20000$ cases, and strong duality numerically for $d=2,4,6$.) Note that $F(D)$ is *not* $\sum_{h\ \mathrm{odd}}(D_0/\ell^h-D_1)_+$: for $\ell=5$ and $D=(1000,10)$ the two are $200.42$ and $190$; for $D=(1000,250)$ they are $52.08$ and $0$. One has $F(D)\ge\sum_{h\ \mathrm{odd}}(D_0/\ell^h-D_1)_+$, with equality only for $D_1=0$. In the source the sum of the shape (III.77) is the term $\mathrm{top}(s)$. Here it comes from Lemma 6; on the route of the final theorem it is the statement `asmA_top`. The linear program governs the rows other than the top rows.
