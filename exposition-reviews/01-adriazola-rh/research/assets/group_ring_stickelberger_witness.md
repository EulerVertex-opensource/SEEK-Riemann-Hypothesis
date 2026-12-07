---
type: lemma
title: "The group-ring polynomial of a Stickelberger system"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.1, \"The group-ring polynomial\", p. 104"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_g_selmer]
---
For an integral Stickelberger element $\Theta_J=\sum_b c_b[b]$, put
$P_J(X)=\sum_b c_b\prod_j(1+X_j)^{h_j(b)}$, using the nonnegative
representatives of the exponents. Here the characters descend to the ray
class group in which $b$ ranges. Substitution of roots of unity recovers exactly
the character evaluation. Suppose the one-prime norm relation multiplies this
evaluation by $(1-\alpha q_w^{-d})(1-\alpha^{-1}q_w^{-d})$ for each
$d$ in a fixed list of $r$ exponents, with $q_w$ the prime norm and
$\alpha=\vartheta(\phi_w)\psi(\phi_w)$ for a character of the lower level.
Assume the coefficients and $\vartheta$ are integral with $\vartheta$ unit
valued. Put $\beta'=v(\boldsymbol{1}(\Theta_\varnothing))+
2r v(\vartheta(g_0)-1)<\infty$ with $\vartheta(g_0)\ne1$.
Choose $M'>\beta'+1$, and require $Nu\geq M'$ and
$v(\vartheta(\phi_{w_0})-\vartheta(g_0))\geq M'$. At $w_0$ and the trivial
character the Euler factors are congruent modulo valuation $M'$ to
$1-\vartheta(g_0)^{\pm1}$ since $q_{w_0}\equiv1\pmod{\ell^N}$.
If $r>0$ these differences have valuation $<M'$; if $r=0$ there is no factor.
Hence the one-variable evaluation $F_0(Y)$ of $\Theta_{\{w_0\}}$ using
$h_{w_0}$ has $v(F_0(0))\leq\beta'$.

Then at a generic point $y$ of valuation $u$ with $2Du<1$, $D=r(|J|-1)$, the line restriction $P_*$ of $P_J$ satisfies $v(P_*(y))\le\beta'+2Du$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Set $Z=1+Y$ and $D=r(|J|-1)$. On the line $X_{w_0}=Y$, $X_w=0$ otherwise,
denote $P_J$ by $P_*(Y)$. At every $Z$ of order dividing $\ell^N$, successive
applications of the norm relation give

$$
Z^D P_*(Y)= F_0(Y)
\prod_{w\ne w_0}\prod_d
(1-A_wq_w^{-d} Z)(Z-A_w^{-1}q_w^{-d}),
\qquad A_w=\vartheta(\phi_w).
$$
Indeed $h_{w_0}(\phi_w)=1$ at these primes. Subtracting the right side
from the left yields an integral polynomial divisible by $Z^{\ell^N}-1$,
by monic division and the $\ell^N$ distinct roots in characteristic zero.
The product on the right has degree $2D$ and unit leading coefficient.
At a point $v(y)=u$ generic for this product and $F_0$, its value times
$F_0(y)$ has valuation at most $\beta'+2Du$. For $2Du<1$ this
is strictly below $M'$. Meanwhile $v((1+y)^{\ell^N}-1)\geq Nu$ by the
geometric sum estimate above. The congruence therefore gives
$v(P_*(y))\leq\beta'+2Du$, since $1+y$ is a unit.
This supplies the required witness on the same auxiliary set for each system.
