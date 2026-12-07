---
type: theorem
title: "A common root-of-unity point for many polynomials"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.1, pp. 75-76"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_d_finite]
---
Fix a prime $\ell$. Let $v$ be the ordinary additive valuation on
$\overline{\mathbb Q}_\ell$, with $v(\ell)=1$, $v(0)=+\infty$;
write $\mathcal O$ for its valuation ring. Fix a bound $s_0$ on the
number of variables, a positive rational $u$, a nonnegative real
$\beta$, and $\epsilon>0$. There exists an integer $h_0$ such
that the following holds. Let $P_i$ be any finite collection of
polynomials over $\mathcal O$ in $s\le s_0$ variables and let
$x_i\in\mathcal O^s$ satisfy

$$
v(x_{ij})\ge u,\qquad \sum_i v(P_i(x_i))\le\beta.
$$
There exist $\ell^{h_0}$-th roots of unity $\zeta_j$, common to all
$i$, such that $v(\zeta_j-1)\le u$ and

$$
v\bigl(P_i((\zeta_j-1)_j)\bigr)\le v(P_i(x_i))+\epsilon
\quad\text{for every }i .
$$
There is no degree restriction on $P_i$.

## Proof

For nonzero $g=\sum a_k Y^k\in\mathcal O[Y]$, put
$v_w(g)=\min_k(v(a_k)+kw)$. This is additive on products for
$w\ge0$: in the product take the sum of the smallest indices
attaining the minima in each factor. Only their product attains the
minimum at that index. Factoring $g$ into linear factors over
$\overline{\mathbb Q}_\ell$ now gives

$$
v_w(g)=v_0(g)+\sum_{v(\alpha)\ge0}\min(w,v(\alpha)),
$$
with roots counted with multiplicity. Indeed each nonintegral root
already contributes $v(\alpha)$ at $w=0$ and at $w\ge0$.
For $v(y)=w$, all factors except those with $v(\alpha)=w$
have $v(y-\alpha)=\min(w,v(\alpha))$.

Write $\rho_h=1/\varphi(\ell^h)$, $h\ge1$. Every primitive
$\ell^h$-th root has $v(\zeta-1)=\rho_h$: its conjugates have
the same valuation and their product, up to sign, is
$\Phi_{\ell^h}(1)=\ell$. Fix $0<\delta<1$, $B\ge0$.
Choose $h_0$ so large that

$$
B<\delta\sum_{h\in\mathcal H}\frac1{h+1},\qquad
\mathcal H=\{1\le h\le h_0:\rho_h\le u\}.
$$
This is possible by divergence of the harmonic series. If
$v_u(g)\le B$, and $R_h$ is the multiset of roots with valuation
$\rho_h$, the distinctness of the $\rho_h$ and the factor formula
give $\sum_{h\in\mathcal H}|R_h|\rho_h\le v_u(g)$.
Some $h$ therefore satisfies $|R_h|\rho_h(h+1)\le\delta$.

For $\alpha\in R_h$, apply the same factor formula to
$F(Y)=(Y+1+\alpha)^{\ell^h}-1$. Its roots include
$\zeta-1-\alpha$ for every primitive $\ell^h$-th root $\zeta$.
The coefficient of $Y$ has valuation $h$ because $1+\alpha$ is
a unit. Hence

$$
\sum_{\zeta\ \mathrm{primitive}}\min\{1,v(\zeta-1-\alpha)\}
\le v_1(F)\le h+1.
$$
Averaging over the $1/\rho_h$ primitive roots yields one $\zeta$
for which the sum over $\alpha\in R_h$ is at most
$|R_h|\rho_h(h+1)\le\delta<1$. Every truncated valuation in this
last sum equals the untruncated valuation. Returning to the factors
of $g$, we obtain

$$
v(g(\zeta-1))\le v_{\rho_h}(g)+\delta.
$$
Take $\delta=\min(1,\epsilon)/(s_0+2)$ and use $B=\beta+1$
in choosing $h_0$. Move one coordinate at a time. At a coordinate
still to be moved let $g_i(Y)$ denote $P_i$ evaluated at its
current coordinates except for this one. Its old coordinate has
valuation at least $u$. Apply the one-variable result to
$g=\prod_i g_i$, whose $v_u$ is at most the sum of the old
valuations. The excesses
$v(g_i(\zeta-1))-v_{\rho_h}(g_i)$ are nonnegative and sum to at
most $\delta$. Since each $v_{\rho_h}(g_i)$ is at most the
old evaluation, each valuation and their sum increase by at most
$\delta$ at this step. In particular the sum stays below
$\beta+1$ at all steps. After at most $s_0$ steps the total
increase for each evaluation is at most $\epsilon$. The chosen
$h_0$ depends only on the prescribed initial bounds.
