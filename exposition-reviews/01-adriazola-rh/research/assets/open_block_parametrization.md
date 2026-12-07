---
type: lemma
title: "The last entry and the open blocks"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.6, \"The last entry and the blocks\", pp. 95-96"
depends_on: [bruhat_rational_normal_form, f4_from_fitted_model]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_f_open_cell]
---
In the rational normal form, with $t=h(z,\sigma z)$: $t\bar t-N^2=Nh(\omega,\omega)$, the nonzero-discriminant condition forces $\omega\ne0$ and $|t|_v^2>N^2$ at every archimedean place, and $t=D_{u+1}/D_u$. All $p_i$ and $t$ lie in a finite set $A$ of ratios of algebraic integers; for fixed classes, reduction and link every contributing term has the same $\sigma$; and, assuming absolute summability, the cut block equals the sum over heads $p\in A^u$, with no labeling multiplicity across blocks.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For $t=h(z,\sigma z)$ write $\sigma z=\omega-(t/N)z$ with
$\omega\in X_0$. Preservation of its length gives

$$
t\bar t-N^2=N h(\omega,\omega).
$$
The frame determinant and penultimate minor of $w_p\sigma$ are
$t\prod p_i$ and $\prod p_i$. Thus the nonzero-discriminant
condition forces $\omega\ne0$, and $|t|_v^2>N^2$ at every
archimedean place (ordinary complex absolute value). It also gives
$t=D_{u+1}/D_u$.

For a contributing cut term, both archimedean arguments have Bessel
length at most $b^{6n+2}$, with $n=u+1$. Move each independently to
its reduced box by the class congruence unipotents of
§F.2. Each frame column now has norm at most
$b^{37n}$. The pairings of the two frames, converted back by their
scales, have modulus at most $Nb^{74n}\le b^{134n}$ since
$N\le b^{60n}$; the corresponding rational pairings are algebraic
integers by the class-basis calculation. Their leading minors are
unchanged by the two upper unitriangular frame operations. Expansion
of a $j$-by-$j$ determinant for $j\le n\le b$ bounds its squared
modulus at every embedding by $n^{2n}b^{268n^2}\le b^{270n^2}$.
Only finitely many algebraic integers satisfy this bound. Put $A$
equal to the set of ratios of the nonzero members of this finite set. Then all
$p_i$ and $t$ lie in $A$. For fixed classes $c,c'$, reduction $s$ and
link $\Lambda$, every contributing term has the same $\sigma$ by
the graph description. Assuming absolute summability of the cut amplitudes, summing first over $U(E)\times U(E)$ and then
over the finitely many heads $p\in A^u$ gives exactly the cut block:
enforce the original class and reduction restrictions on each term.
The rational normal form proves injectivity of this parametrization
and absolute summability justifies the regrouping. Across blocks,
$(c,c',s,\sigma)$ determines $\Lambda$ and hence the block.
Consequently summing the squares of these block sums incurs no
multiplicity. It suffices to bound every finite collection and then
take the supremum.

For an integral representative in the moved frames the same elimination
works outside a finite conjugation-stable set containing the support
of the pivots, their inverses, the level, and the frame denominators:
each step divides only by its pivot or its conjugate and uses the
integral Hermitian pairing. Class changes on $X_0$ fix the hyperbolic
pairs and $z$, so the middle factor after elimination is the
class-translated middle isometry. This explains the integrality
condition on the floor-group factors in the finite-place sum. Absolute convergence and the bounds on the resulting orbital integrals enter separately.

The rational elimination and link identification above correspond to
rational elimination,
uniqueness, and
the graph of the middle isometry.
The block reindexing occurs in
the sum over heads.
