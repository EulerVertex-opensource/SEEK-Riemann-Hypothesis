---
type: lemma
title: "Rational normal form on the open cell"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.6, \"Rational normal form\", p. 95"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_f_open_cell]
---
Write the Hermitian space as $X\oplus H\oplus X^*$ in a Witt basis,
where $X$ has ordered basis $e_1,\ldots,e_u$, $X^*$ has its dual
isotropic basis, and $H=X_0\perp Ez$ with $X_0$ standard positive
definite and $h(z,z)=-N$. Use the convention that $h$ is linear in the
second argument. Let $U$ be the unipotent radical of the stabilizer of
the complete flag in $X$. For $g$ write $D_j$ for the leading minor
of order $j$ of the matrix of pairings of $(e_1,\ldots,e_u,z)$
with its $g$-image, and $D_0=1$.

If $D_j\ne0$ for $1\le j\le u$, there is a unique expression $g=vw_p\sigma v'^{-1}$ with $v,v'\in U(E)$, $p_i\in E^\times$, and $\sigma$ fixing the hyperbolic pairs and acting on $H$ by an isometry; here $w_pe_i=p_ie_i^*$, $w_pe_i^*=\bar p_i^{-1}e_i$, $w_p=1$ on $H$, and $p_i=D_i/D_{i-1}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Indeed, in the first hyperbolic
pair put $p=h(e_1,g e_1)$. The isotropic column $g e_1/p$ has the
form $e_1^*+y+c e_1$ in its orthogonal splitting, where
$c+\bar c=-h(y,y)$. There is a unipotent isometry $v_1$ fixing
$e_1$, sending $e_1^*$ to this column and sending a middle vector
$h_0$ to $h_0-h(y,h_0)e_1$. Hence $(v_1 w_1(p))^{-1}g$ fixes $e_1$.
Any isometry fixing $e_1$ factors as the extension of its induced
isometry on $e_1^\perp/E e_1$ times a unipotent of this same form:
after removing the induced isometry, the image of $e_1^*$ determines
$y,c$, and preservation of the pairings determines the other columns.
Iterate on the quotient. Left and right flag unipotents preserve each
leading minor (they act on the first $j$ frame vectors by
unitriangular operations, also when the last vector is $z$). Thus the
successive pivots are $p_i=D_i/D_{i-1}$ and the recursion can run to
completion. For uniqueness, two expressions have the same pivots.
The middle isometry is also determined: the relation on $X^\perp/X$
consisting of the pairs of classes of $a,g^{-1}a$ with
$a\in X^\perp\cap g X^\perp$ is invariant under the two unipotents,
and for $w_p\sigma$ it is the graph of $\sigma|_H$, with the second
coordinate as input. Finally $w_p\sigma$ conjugates $U$ to the
opposite flag unipotent; their intersection is trivial, by block
triangularity in opposite orders. This determines both unipotents.
