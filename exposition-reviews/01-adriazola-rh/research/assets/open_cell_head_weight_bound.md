---
type: lemma
title: "Weight of the heads in the open-cell sieve"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma F.5, p. 98"
depends_on: []
uses_definitions: []
tags: [appendix]
---
Write $n=\varrho+1$, $f=[E:\mathbb Q]/2$, and let $v$ run over one embedding of the CM field $E$ from each conjugate pair, with ordinary complex modulus. Let $\Sigma$ be the finite set of places used for integration; it may contain places beyond those at which vectors are fixed. The constants from the filling used below are

$$
b\ge1000,\quad n\ge 10^5,\quad a_0=|\operatorname{disc}E|^{1/(2f)}\le b,\qquad
1\le g_v\le b^{23},\qquad 1\le N\le b^{60n}.
$$
Put $t_{va}=g_v^{2(\varrho-a)}/N$ for $0\le a\le\varrho$ and $P_a=(2/a_0)^f/\prod_v t_{va}^2$. An entry list is a finite set $A\subset E^\times$ integral off $\Sigma$. For a head $p\in A^i$, put $d_j=p_1\cdots p_j$ and $c_{vj}=\prod_{a=0}^{j-1}t_{va}$ for $1\le j\le i$. For an element $d\ne0$ integral at $\Sigma$, set $I_\Sigma(d)=\prod_{w\in \Sigma} q_w^{v_w(d)}$, with the additive valuations normalized by a uniformizer. Set $R=b^{60n^2}$.
The weight $w_i(p)$ is zero unless all $d_j$ are integral at $\Sigma$ and $|c_{vj}v(d_j)|\le R$ at every $v$. On that support it equals

$$
\prod_{j=1}^i\left(I_\Sigma(d_j)^{1/2}\prod_v\max\{1,|c_{vj}v(d_j)|^{-1}\}\right)^{n^6}.
$$
For $0\le i\le\varrho$ and every entry list,

$$
\left(\sum_{p\in A^i}w_i(p)\right)^2
\le b^{400n^9f}\prod_{a<i}P_a .
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

On the support, $d_j\in\mathcal O_E$, and $c_{vj}^{-1}\le N^j\le R$, hence $|v(d_j)|\le R^2$. Since $I_\Sigma(d_j)$ divides $|N_{E/\mathbb Q}d_j|$, the factor before the power $n^6$ is at most

$$
\prod_v\max\{|v(d_j)|,c_{vj}^{-1}\}\le R^{2f}.
$$
Thus each weight is at most $b^{120n^8fi}$. The head is recovered by successive quotients of its partial products. Distinct integers in the Minkowski embedding have sup distance at least one, since the norm of their difference is a nonzero integer. Disjoint open balls of radius $1/2$ for that norm show that the number of integers of norm at most $R^2$ in the sup metric is at most $(1+2R^2)^{2f}$. Thus

$$
\sum_p w_i(p)\le (1+2R^2)^{2fi} b^{120n^8fi}\le b^{130n^9f}.
$$
Indeed $1+2R^2\le b^{120n^2+1}$ and $2n(120n^2+1)\le10n^9$. Also $t_{va}\le b^{46\varrho}$ yields $\prod_{a<i}P_a\ge b^{-(1+92\varrho)if}\ge b^{-100n^2f}$. Squaring and using $260n^9+100n^2\le400n^9$ proves the claim.
