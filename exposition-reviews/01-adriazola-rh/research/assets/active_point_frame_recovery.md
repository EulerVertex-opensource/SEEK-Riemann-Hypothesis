---
type: proposition
title: "Integral recovery of a position from its frame"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition B.1, p. 68"
depends_on: []
uses_definitions: []
tags: [appendix]
---
We prove the stable-product and reconstruction assertions in the second
input of Appendix B.  The argument takes place over the
entire product of chosen finite places.  Let $A=\prod_v A_v$ be their
product of local fields, $R=\prod_v\mathcal O_v$, and normalize additive
measure by $\operatorname{vol}(R)=1$.  Write $L$ for the coordinate
$R$-lattice of the local Hermitian space and $h$ for its form, linear in
the second argument.  The form is integral and unimodular on $L$.
Write $E_i=\sum_{a<i} A e_a$ for its isotropic frame flag, with
$0\le i\le\varrho$, and $Y_i=E_i^\perp/E_i$.  The Bessel unipotent
group $U$ preserves the flag, fixes $e_i$ modulo $E_i$, and acts
as the identity on $Y_{\varrho}$.  These are the diagonal blocks
of the defining upper unitriangular matrices.  Let $K$ be the
stabilizer of $L$, and $K_M$ its kernel on $L/ML$.  The level $M$
is integral, fixed by the involution and nonzero in each factor.

For $g,g'=gx$ and $w\in E_i^\perp$, call $w'$ a matching lift if

$$
w'-w\in E_i,\qquad g^{-1}w\in L,\qquad
g'^{-1}w'-g^{-1}w\in ML .
$$
Define $I_i$ to be the set of values $h(e_i,w)$ for $w$ admitting such
a lift.  At an active point there exist $u,v\in U$ such that

$$
C=ug\in K,\qquad C'=vg'\in K,\qquad C^{-1}C'\in K_M .
\tag{*}
$$
Indeed the finite Bessel vector at $y$ has coordinates
$\chi_M(yc^{-1})$ indexed by $c\in Z/K_M$. A nonzero inner product at
$g,g'$ gives one coordinate in which both entries are nonzero. Its
support is $U K_M$, so one can choose $u,v$ with
$ugc^{-1},vg'c^{-1}\in K_M$; now use $c\in K$ and normality.

At each active point $I_i=c_iR$ for some $c_i\in R\cap A^\times$,
and its depth is $[R:I_i]$. If every $I_i$ has index one, then
$x\in K_M$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The pairs $(w,w')$ with $w\in E_i^\perp$ and $w'-w\in E_i$
form an $A$-subspace. Intersect it with the inverse image of
$L\oplus L$ under the invertible linear map

$$
(w,w')\longmapsto (g^{-1}w,M^{-1}(g'^{-1}w'-g^{-1}w)).
$$
The intersection is a full lattice in this subspace: over each DVR
one clears denominators of a basis, and a submodule of a finite free
module is finitely generated. Its image by $(w,w')\mapsto h(e_i,w)$
is a full fractional ideal in every factor, since $(e_i^*,e_i^*)$
has image one for the hyperbolic dual $e_i^*$. Thus $I_i=c_iR$
for a componentwise nonzero generator. Put $f=u^{-1}e_i$ and
$f'=v^{-1}e_i$. These represent $e_i$ modulo $E_i$, and
$g^{-1}f=C^{-1}e_i$, $g'^{-1}f'=C'^{-1}e_i$ both belong to $L$.
For $w\perp E_i$ with $g^{-1}w\in L$,
$h(e_i,w)=h(g^{-1}f,g^{-1}w)\in R$. This gives $I_i\subset R$.
Its inverse volume, the depth by definition, is its index.

Suppose now $I_i=R$ for all $i$. We prove by decreasing induction on
$i$ that every $w\in E_i^\perp$ with $g^{-1}w\in L$ has a matching
lift. For $i=\varrho$ take $w'=v^{-1}u w$. Its class agrees with $w$
by the action on $Y_{\varrho}$. Moreover $g'^{-1}w'=C'^{-1}C g^{-1}w$,
which is congruent to $g^{-1}w$ by $(*)$.

For the induction step choose $z\in E_i^\perp$ and its matching
lift $z'$ with $h(e_i,z)=1$. Put $\alpha=h(e_i,w)\in R$ and
$w_0=w-\alpha z$. Then $w_0\perp E_{i+1}$ and $g^{-1}w_0\in L$.
By induction it has a matching lift $w_0'$ modulo $E_{i+1}$.
Write $w_0'-w_0=\mu e_i+t$ with $t\in E_i$. Then

$$
\mu=h(z',w_0')-h(z,w_0)\in MR.
$$
Indeed $z'-z\in E_i$, $w_0'\perp E_i$, and $h(z,e_i)=1$.
The two pairings are congruent modulo $M$ on applying $g'^{-1}$ and
$g^{-1}$ respectively, since both pairs of vectors are integral and
congruent modulo $ML$. Now $w'=\alpha z'+w_0'-\mu f'$ has the same
class as $w$ modulo $E_i$, and the subtracted term is zero modulo
$ML$ after applying $g'^{-1}$. This proves the induction.
At $i=0$ the only lift of $w$ is $w$ itself. Taking $w$ in the
columns of $g$ gives $(x^{-1}-1)L\subset ML$. Taking the Hermitian
adjoint and using unimodularity gives $(x-1)L\subset ML$ as well.
Thus $x\in K_M$.
