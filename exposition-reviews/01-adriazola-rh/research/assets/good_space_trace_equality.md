---
type: theorem
title: "Equality of traces on the good spaces of different real forms"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix C, eq. (C.1), p. 71; proof Appendix C.3, pp. 73-74"
depends_on: [two_place_trace_comparison, parahoric_double_coset_identity]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_trace_pretrace_expansion, hypothesis_trace_elliptic_orbital]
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

Under trace inputs (i) and (iii), (C.1) holds.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Removal of the auxiliary local condition (source):

The positive powers of $P$ are supported on matrices reducing to block
form $\left(\begin{smallmatrix}0&*\\0&B\end{smallmatrix}\right)$ with
$B$ invertible. Products and right multiplication by $J$ preserve that
shape, so zero is a simple root. Removing the place $v$ from $a$ and
cutting there preserve the radical sums at $w$: locally at $v$ all
translates in $a$ are integral and at $w$ the last factor has the
vanishing proved above. Equivalently the removed test is constant along
the $v$ component before cutting, and the cut imposes the independent
$J$ indicator there. Left convolution preserves the vanishing for every
positive power. The two-place result therefore equates
$\operatorname{tr}(A^hP^j)$ on the two fine-level spaces for all $h,j\ge1$.

To recover $\operatorname{tr}(AE_0)$, fix $j$ and decompose into generalized
eigenspaces of $A$. On the $\alpha$-space the trace of $A^hP^j$ equals
$\alpha^h\operatorname{tr} P^j$, since $P$ commutes with the nilpotent
part. For the union of nonzero eigenvalues of the two actions, the
matrix $(\alpha^h)_{1\le h\le N}$ is invertible by Vandermonde, with
$N$ the number of such eigenvalues. Thus the positive power sums of $P$
agree on each nonzero $\alpha$-space. Equation (C.2)
makes $P$ invertible there. Positive power sums determine its multiset
of nonzero eigenvalues with multiplicities, by the same Vandermonde
argument. On this space $B_\alpha$ take determinants in
(C.2) to get

$$
|\det(P\mid B_\alpha)|^2
=(q^{r-2})^{\dim B_\alpha}(q^r)^{\operatorname{rank}(E_0\mid B_\alpha)} .
$$
Both $P$ and $P^*$ preserve $B_\alpha$, so the restriction still has
the stated adjoint. The common dimension and determinant fix the rank.
Summing $\alpha\operatorname{rank}(E_0\mid B_\alpha)$ gives the desired
old-level trace; $\alpha=0$ contributes zero. This removes the
second-place hypothesis for $T e_c$. Finally
$\operatorname{tr}(T\mid M_s^g)=\operatorname{tr}(Te_0\mid M_s)$
because $T$ preserves the range of the idempotent. Summation over $c$
gives (C.1).
