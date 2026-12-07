---
type: lemma
title: "Summation of the dual-frequency majorant"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma F.6, p. 98"
depends_on: []
uses_definitions: []
tags: [appendix]
---
For $y\in E^\times$ integral off $\Sigma$, extend $I_\Sigma(y)=\prod_{w\in \Sigma}q_w^{v_w(y)}$ to rational values, and put $D(y)=N(\{a\in\mathcal O_E:ay\in\mathcal O_E\})$. Then $D(y)=\prod_{w\in \Sigma}q_w^{\max(0,-v_w(y))}$ and $I_\Sigma(y)\le |N_{E/\mathbb Q}y|$. For $d\ge0$ set $h_d(s)=s^d\min(1,s)^6$.

Suppose $c_v\in\mathbb C^\times$, $|c_v|^{-1}\le x_v\le B$, $B\ge1$. For every finite set $X$ of nonzero $\Sigma$-integers,

$$
\sum_{y\in X}\frac{I_\Sigma(y)^{d/2}}{D(y)^3}
\prod_v h_d(|c_vv(y)|^{-1})
\ \le\ \prod_v x_v^d (bB^2)^{3f}.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The norm bound cancels the factors $|v(y)|^{-d}$. Since $\min(1,|c_v v(y)|^{-1})\le B/\max(1,|v(y)|)$, it suffices to sum $D(y)^{-3}\prod_v\max(1,|v(y)|)^{-6}$ and bound the result by $b^{3f}$.
Fix the denominator ideal $\mathfrak d$, of norm $D$, and partition by $2^{m_v}\le\max(1,|v(y)|)<2^{m_v+1}$, $m_v\ge0$. All these points lie in $\mathfrak d^{-1}$. Divide the $v$-coordinate by $L_v=2^{m_v+1}$. Distinct scaled points have sup distance at least $s=(D\prod_v L_v^2)^{-1/(2f)}$, since the norm of a nonzero difference in $\mathfrak d^{-1}$ is at least $1/D$. Packing disjoint balls of radius $s/2$ in the sup ball of radius $1+s/2$ bounds the count by $(1+2/s)^{2f}\le 3^{2f}D\prod_v L_v^2$. Summing the dyadic boxes costs at most $(36\sum_{m\ge0}2^{-4m})^fD$ before the factor $D^{-3}$. Finally $\sum_{\mathfrak d}N\mathfrak d^{-2}=\zeta_E(2)\le\zeta(2)^{2f}<4^f$ by the Euler products. The resulting constant $(36\cdot16/15\cdot4)^f$ is below $b^{3f}$.
