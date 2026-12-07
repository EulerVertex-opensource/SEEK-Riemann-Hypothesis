---
type: lemma
title: "Weak duality for the flow linear program"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §5, (III.96), p. 91"
uses_definitions: [flow_linear_program]
tags: [part-iii, divisibility, linear-programming]
---

# Weak duality for the flow linear program

For a flow $\psi$ and a dual $\sigma$, $\sum_{s,i}\psi(s,i)\le\sum_s\sigma(s)D(s)$; hence $\sum_sD(s)(\gamma-\sigma(s))\le F(D)$ for every dual.

## Proof

Transcribed from the source (the passage that gives the argument):

*Weak duality, proved here.* For a flow $\psi$ and a dual $\sigma$,
$$
\sum_{s,i}\psi(s,i)\ \le\ \sum_{s,i}\psi(s,i)\big(\ell^i\sigma(s)+\sigma(s+i)\big)
=\sum_s\sigma(s)\Big(\sum_i\ell^i\psi(s,i)+\sum_i\psi(s-i,i)\Big)\ \le\ \sum_s\sigma(s)D(s). \tag{III.96}
$$
 So $\sum_sD(s)(\gamma-\sigma(s))\le F(D)$ for every dual $\sigma$.

*Strong duality, cited.* For $\ell\ge3$ and $d$ even there is a dual $\sigma$ with $\sum_sD(s)(\gamma-\sigma(s))=F(D)$, and with $\ell^i\sigma(s)+\sigma(s+i)\ge1$ for *all* odd $i\ge1$ (Lean: `strongDuality`, of type `LemmaFa`). For a dual with the last property, if $s+\alpha=s'+\alpha'$ and $\alpha+\alpha'$ is odd, then
$$
\ell^\alpha\sigma(s)+\ell^{\alpha'}\sigma(s')\ \ge\ 1: \tag{III.97}
$$
 if $\alpha>\alpha'$ this is $\ell^{\alpha'}$ times $\ell^{\alpha-\alpha'}\sigma(s)+\sigma(s+(\alpha-\alpha'))\ge1$; if $\alpha'>\alpha$ exchange the roles of $(s,\alpha)$ and $(s',\alpha')$ (and $\alpha\ne\alpha'$, since $\alpha+\alpha'$ is odd). So such a $\sigma$, used as radius for all variables at the site $s$, satisfies (III.90).

*Orbits of length two, proved here.* Let $d=2$. Then
$$
\mathrm{maxFlow}(D)=\min\Big(D_0,\,D_1,\,\frac{D_0+D_1}{\ell+1}\Big),\quad
F(D)=\begin{cases}\rho\,(D_0+D_1),&D_1/\ell\le D_0\le\ell D_1,\\
\gamma D_0-(1-\gamma)D_1,&\ell D_1\le D_0,\\ \gamma D_1-(1-\gamma)D_0,&\ell D_0\le D_1.\end{cases} \tag{III.98}
$$
 Indeed, in the first case $\psi=\big(\frac{\ell D_0-D_1}{\ell^2-1},\frac{\ell D_1-D_0}{\ell^2-1}\big)$ is a flow and $\sigma=(\frac1{\ell+1},\frac1{\ell+1})$ a dual, both of value $\frac{D_0+D_1}{\ell+1}$; in the second $\psi=(D_1,0)$ and $\sigma=(0,1)$, of value $D_1$; the third is symmetric. By (III.96) these are optimal. These duals satisfy the inequalities for all odd $i$. (Checked exactly on $20000$ cases, and strong duality numerically for $d=2,4,6$.) Note that $F(D)$ is *not* $\sum_{h\ \mathrm{odd}}(D_0/\ell^h-D_1)_+$: for $\ell=5$ and $D=(1000,10)$ the two are $200.42$ and $190$; for $D=(1000,250)$ they are $52.08$ and $0$. One has $F(D)\ge\sum_{h\ \mathrm{odd}}(D_0/\ell^h-D_1)_+$, with equality only for $D_1=0$. In the source the sum of the shape (III.77) is the term $\mathrm{top}(s)$. Here it comes from Lemma 6; on the route of the final theorem it is the statement `asmA_top`. The linear program governs the rows other than the top rows.
