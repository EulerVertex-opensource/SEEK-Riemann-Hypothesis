---
type: lemma
title: "Small derivatives in one variable at the ramified prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.5, \"Derivatives in one variable\", p. 63"
depends_on: [cm_curve_normal_form]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
Write $p=d$, $v(p)=1$, $\mathcal O=\mathcal O_{\mathbb C_p}$,
$\pi=\sqrt{-d}$ and $\rho=\gamma=1/(2(p-1))$.
We use the following local curve data. The translated coordinate $y(z)=z+O(z^2)$
has integral formal addition law, i.e.$y(z+w)\in\mathcal O[[y(z),y(w)]]$. There is an element
$T\in\mathcal O[[y]]$ satisfying the normalized endomorphism identity
of Appendix A.1. Finally for $\delta_i\in\mathbb Z_p$ with
$\sum_i\delta_i^2=0$ we use the CM theta identity
$\prod_i\theta(\delta_i z)\in\mathcal O[[y]]$, with $\theta(0)=1$.
These are statements about one curve and its normalization.

Let $m_n$ be the smallest valuation of $g^{(n)}(0)$ for $g\in\mathcal O[[y]]$. Then $m_{a+b}\ge m_a+m_b$ and $m_n\le n\gamma$ for every $n$, realized by a monomial $g=y^i$, $i\le n$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Let $m_n$ be the smallest valuation of $g^{(n)}(0)$ as
$g$ ranges over $\mathcal O[[y]]$, with $v(0)=+\infty$.
Only $1,y,\ldots,y^n$ contribute to an $n$th derivative, so the minimum
is attained by one of these powers and is finite since $y^n=z^n+O(z^{n+1})$.
In particular $m_0=0$. For $g\in\mathcal O[[y]]$, the addition law expands
$g(z+w)$ in the products $y(z)^i y(w)^j$ with integral coefficients.
Taking the mixed derivative of orders $a,b$ gives
$m_{a+b}\ge m_a+m_b$.
Put $N=p^j$. The rescaled parameter
$Y(z)=T(\varpi z)/\varpi$, $v(\varpi)=\rho$, satisfies
$Y\equiv\sum_{j\ge0} z^{p^j}\pmod{\pi}$ by the endomorphism recursion in
Appendix A.1. Hence $v([z^N]T)=-(N-1)\rho$.
Legendre's formula gives $v(N!)=(N-1)/(p-1)$ and therefore
$m_N\le (N-1)\gamma$. Fixing $n>0$, write $N=an+r$ with $0\le r<n$.
Superadditivity gives

$$
a m_n+\min_{0\le i<n}m_i\le (N-1)\gamma.
$$
Letting $j$ tend to infinity gives $m_n\le n\gamma$ for every $n$.
This argument yields a monomial $g=y^i$, $i\le n$, realizing the bound.
