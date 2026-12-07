---
type: lemma
title: "Releasing the local conditions along a line"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.1, \"Releasing the local conditions along a line\", pp. 103-104"
depends_on: [one_polynomial_sharp_at_point]
uses_definitions: []
tags: [appendix, appendix_g_selmer]
---
Take $J$ and its distinguished prime $w_0$ as above, write $q=\ell^N$, and
assume the following local specifications. Every $w\in J$ has norm $1\bmod q$.
The anticyclotomic $h_j$ have values $h_j(\gamma_w)=\delta_{jw}$ and
$h_j(\phi_w)=\delta_{jw_0}$ for $w\ne w_0$ (the inertia prescription applies
also to $w_0$). The old $\rho$ is unramified at the new places.
For each nonzero slope at $w$, $\rho(\phi_w)$ and
$\rho(\phi_w^{-c})$ act trivially modulo $\ell^M$.
Fix one datum of rank $n$, and suppose that after releasing the zero slope
at $w_0$ the normalized untwisted length, with all the other ties retained,
is at most $\beta$. This last release costs at most

$$
\sum_{g\in(\phi_{w_0},\phi_{w_0}^{-c})}v(\det(\rho(g)-1)),
$$
where a sum over a displayed pair counts both entries.

Then for rational $0<u\le1$ with $Nu\ge M$ there is $y$ with $v(y)=u$ in a finite extension of the coefficient ring such that, at $x=(y,(s_wy)_{w\ne w_0})$, the normalized length with all auxiliary ties removed is at most $v(F(y))+v(H(y))\le\beta+2n(|J|-1)u$, where

$$
H(Y)=\prod_{w\ne w_0}\prod_{g\in(\phi_w,\phi_w^{-c})}\det((1+Y)\rho(g)-1)
$$
and $F(Y)$ is the restriction to this line of the polynomial of [One polynomial sharp at a chosen point](one_polynomial_sharp_at_point.md) for the retained ties at the origin ($v(F(0))\le\beta$). Consequently there is a polynomial $P$ as in that lemma (over this extension), sharp at $x$, with all coordinates of $x$ of valuation at least $u$ and $v(P(x))\le\beta+2n(|J|-1)u$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

$$
\sum_{g\in(\phi_{w_0},\phi_{w_0}^{-c})}v(\det(\rho(g)-1)),
$$
where a sum over a displayed pair counts both entries. Indeed the untwisted
tame relation gives $(\rho(g)-1)z(\gamma)=0$ modulo $\ell^M$ when $N\geq M$:
Frobenius raises tame inertia to the norm and that norm is $1\bmod\ell^M$.
Evaluation therefore embeds the quotient by the two restored ties into the
two kernels. Each kernel has normalized length at most its determinant
valuation by Smith normal form. If the Frobenius matrices agree with
prescribed comparison matrices modulo $\ell^M$, the same kernel bound
uses the comparison matrices.

For $0<u\leq1$ rational, $Nu\geq M$, take the line
$X_{w_0}=Y$ and $X_w=s_wY$ for $w\ne w_0$. Let $v(y)=u$ in a finite
coefficient extension. For any $\alpha\equiv1\pmod y$, the sum of
$\alpha^j$ for $0\leq j<\ell^N$ has valuation at least $Nu$.
Indeed, factor the sum into $N$ geometric sums of length $\ell$.
Each is congruent to $\ell$ modulo $y$, and $v(\ell)=1\geq u$.
It follows that all $(1+X_w)^q$ specialize to $1\bmod\ell^M$.
The point twist is a representation modulo $\ell^M$. Let $z$ be a solution
for that representation with all auxiliary ties removed. For
$w\ne w_0$ use the pair $\phi,\gamma$ at $w$ or its conjugate inverse.
In the affine representation $g\mapsto(t\mapsto R_x(g)t+z(g))$,
the inertia image has exponent dividing $q$: the linear part is scalar
$\alpha\equiv1\pmod y$ and the translation of its $q$th power is
$(1+\alpha+\cdots+\alpha^{q-1})z(g)=0$. It therefore factors through
the cyclic tame $\ell$-quotient. Frobenius commutes with this inertia
image since the norm is $1\bmod q$; so does its inverse. Comparing the
translations gives

$$
((1+y)\rho(\phi)-1)z(\gamma)=s_w y z(\phi).
$$
The hypotheses on the slope give
$s_w((1+y)\rho(\phi)-1)=s_w y I$ modulo $\ell^M$.
Thus the discrepancy $z(\gamma)-s_w z(\phi)$ is killed by
$(1+y)\rho(\phi)-1$. Evaluating all discrepancies embeds the quotient by
the retained ties into their respective kernels. With

$$
H(Y)=\prod_{w\ne w_0}\,
\prod_{g\in(\phi_w,\phi_w^{-c})}\det((1+Y)\rho(g)-1),
$$
the normalized cost of removing these ties is at most $v(H(y))$.

Apply Lemma G.3 to the retained ties at the origin,
and restrict its polynomial to this line, obtaining $F(Y)$ with
$v(F(0))\leq\beta$. For any integral polynomial $f=\sum a_jY^j$ define
$v_u(f)=\min_j(v(a_j)+ju)$. Finitely many nonzero polynomials attain their
respective $v_u$ at the same point of valuation $u$: write $y=t\xi$ with
$v(t)=u$, divide each $f(tX)$ by a coefficient of minimal valuation, and
choose the nonzero residue of $\xi$ outside the roots of the resulting
nonzero residue polynomials. A finite unramified extension supplies this
residue. Since $H$ has unit leading coefficient and degree
$2n(|J|-1)$, at this point

$$
v(F(y))+v(H(y))\leq\beta+2n(|J|-1)u .
$$

This bounds the untied normalized length at $x=(y,(s_wy)_{w\ne w_0})$.
Applying Lemma G.3 at $x$ to the untied module now
gives the desired polynomial, with $v(P(x))$ bounded by the same quantity
and all coordinates of valuation at least $u$.
