---
type: lemma
title: "The numerical bound from representation data"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.2, \"The numerical bound from representation data\", p. 108"
depends_on: []
uses_definitions: [terminal_selmer_datum]
tags: [appendix, appendix_g_selmer]
---
Write $f=r_2(E)$ and $G_0$ for the order of the product of finite general linear groups in the determinant datum. Suppose $S$ consists of the places over $\ell p_0p_1$, at each $w\in S$ away from $\ell$ (and for $g_0,g_0^{-c}$) there is an inertial $u_w$ with $v(\det(\rho(u_w)-1))\le nv_\ell(G_0)$, and there is $g\in G$ acting by a scalar unit $\alpha$ with $g^{-c}$ acting by $\alpha'=\chi_{\rm cyc}(g)^{t-1}\alpha$ with $t\ge1$, $\chi_{\rm cyc}(g)=p_h^n$ for some $h\in\{0,1\}$, $nt$ at most the dimension of the general linear block at $p_h$. Then the normalized sum of the global, local and first-prime terms is at most $(4f+3)nv_\ell(G_0)$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (cites [milneADT, Part I]):

Write $f=r_2(E)$ and $G_0$ for the order of the product of finite general
linear groups in the determinant datum. Suppose $S$ consists of the places
over $\ell p_0p_1$. At each $w\in S$ away from $\ell$ assume there is an
inertial $u_w$ with $v(\det(\rho(u_w)-1))\le n v_\ell(G_0)$. The local
Euler characteristic formula at residue characteristic different from $\ell$,
together with Tate duality [milneADT, Part I], gives

$$
\lambda_O Z^1(E_w,W)-\lambda_O W=\lambda_O H^0(E_w,W^*).
$$
Indeed $\lambda H^1=\lambda H^0+\lambda H^2$ and
$\lambda B^1=\lambda W-\lambda H^0$. The group of dual invariants is
killed by $\rho^*(u_w)-1$. Since inertia fixes the $\ell$-power roots of
unity here, its kernel has length at most $v_\pi(\det(\rho(u_w)-1))$
by duality and Smith normal form. This bounds the restricted cocycles
as well. There are at most $4f$ such places. Assume the same determinant
bound for each of $g_0,g_0^{-c}$, giving two further terms for the first
prime.

For the global term suppose there is $g\in G$ acting by a scalar unit
$\alpha$, with $g^{-c}$ acting by another scalar unit $\alpha'$.
Each equivariant map $W\to W^{*c}$ takes values killed by
$\delta=\alpha-\chi_{\rm cyc}(g)\alpha'$.
Its value at a fixed standard basis vector determines the map, since
the full matrix algebra is spanned by the action. The $\delta$-torsion
of $W^*$ has length at most $n v_\pi(\delta)$, hence this also bounds
the length of the space of such maps. In particular, if for some
$h\in\{0,1\}$ one has $\chi_{\rm cyc}(g)=p_h^n$ and
$\alpha'=\chi_{\rm cyc}(g)^{t-1}\alpha$ with $t\ge1$, the normalized
global term is at most $n v_\ell(p_h^{nt}-1)$. When $nt$ is at most
the dimension of the general linear block at $p_h$, the integer
$p_h^{nt}-1$ divides its order: the order contains the factor
$p_h^{d nt}-1$ for residue degree $d\ge1$. Thus the normalized sum of the
global, local, and first-prime terms is at most
$(4f+3)n v_\ell(G_0)$. This argument needs the scalar and inertial
determinant information on the actual representations; it does not
construct an attached representation from a Hecke eigensystem.
