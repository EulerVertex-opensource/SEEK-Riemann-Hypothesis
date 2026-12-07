---
type: lemma
title: "A cuspidal component from a good label"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix C.1, pp. 71-72"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_c_trace]
---
Let $V_s,V_{s'}$ be two of the rank-$r$ hermitian spaces $Y_0,W_j$
with the prescribed finite frames. These frames identify their groups of
finite adelic points and their principal level $K$. They have a common
doubled Harish--Chandra parameter $l$ and possibly different real
signatures $s,s'$. Write $M_s$ for the space of forms of type $l$ at
level $K$, $e_0$ for the good projector and $M_s^g=e_0M_s$. The Hecke
algebra $\mathcal H$ used here consists of the spherical operators away
from the chosen places, acting simultaneously on the different spaces.
For its elements the desired equality is

$$
\operatorname{tr}(T\mid M_s^g)=\operatorname{tr}(T\mid M_{s'}^g)
\qquad(T\in\mathcal H). \tag{C.1}
$$
We derive this under the geometric inputs specified below. The spreading
argument needs $T=1$ at $j=m$. The chain determinant also needs a common
Hecke operator at each $j$.

Each good tuple has, at some chosen place $w$ above the first level prime, a primitive degree-$r$ label indexing Green's cuspidal character $\chi$ of $G_w=\mathrm{GL}_r(k_w)$. Consequently, for every $T\in\mathcal H$, the finite test function of $Te_c$ has vanishing radical sums at $w$: $\sum_{u\in N}\chi(aub)=0$ for every proper coordinate maximal parabolic radical $N$ and all $a,b$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (cites [green, §8, Theorem 14]):

At the chosen split places the principal level is the kernel of reduction
onto the product of the finite groups $G_w=\mathrm{GL}_r(k_w)$.
The good idempotent is $e_0=\sum_c e_c$, where $c$ ranges over the good
tuples and $e_c$ is the tensor product of their character idempotents.
Each good tuple has a primitive degree-$r$ label at some $w$ above
the first level prime. Its root in $\mathbb F_{q^r}$,
$q=|k_w|$, generates $\mathbb F_{q^r}^{\times}$. Under the chosen
identification with its character group this gives a character of order
$q^r-1$. Its Frobenius orbit has length $r$, since $0<q^h-1<q^r-1$
for $0<h<r$. The irreducible factor of the label therefore indexes
Green's cuspidal character $\chi$ of $G_w$, corresponding to the degree-$r$
orbit and the one-box partition [green, §8, Theorem 14].

Here is the vanishing that the trace comparison requires. Let $N$ be
the unipotent radical of a proper coordinate maximal parabolic, and
let $\pi$ afford $\chi$. The averaging operator
$|N|^{-1}\sum_{u\in N}\pi(u)$ projects onto $\pi^N=0$ by cuspidality.
Multiplication on the left and right and taking the trace gives
$\sum_{u\in N}\chi(aub)=0$ for every $a,b\in G_w$. The coefficients of
the central idempotent are $\chi(1)\overline{\chi(g)}/|G_w|$.
Their sums over these translates also vanish. The map
$Z\mapsto 1+pZ(1-p)$, with $p$ the projection onto the chosen
coordinate subspace, covers $N$ with constant fibre size, so summing
over all matrices $Z$ gives the same vanishing. In $e_c$ the remaining
finite factors are constant during this summation.

Lift the tuple idempotent by a section of reduction and convolve with
$\mathbf 1_K$. On the standard maximal compact this function is the
coefficient function of $e_c$ evaluated at the reduction: precisely the
chosen lift of that reduction contributes. Outside the compact it
vanishes. Right multiplication by the local integral lifts of $N$ stays
in the same compact coset. Thus all the local radical sums that define
cuspidality at $w$ vanish. Convolution on the left by the group-algebra
representative of $T$ preserves these sums. This proves the local
hypothesis for the finite test function of $T e_c$.
