---
type: lemma
title: "Support and orbit weights of the reduced cutoff"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.2, \"Support and orbit weights\", p. 89"
depends_on: [rational_frame_separation, frame_integral_families]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f4_cutoff_frame_box]
tags: [appendix, appendix_f_open_cell]
---
Take, in rational frame coordinates, a reduced cutoff supported where the entries above the diagonal in the Gram–Schmidt coefficient matrix (before archimedean rescaling) belong to a residue domain for $M\mathcal O_E$ of sup radius $b^{26}$. Then:

- each frame vector of a contributing term has norm at most $nb^{26}\ell(y_v)\le b^{27}\ell(y_v)$, hence at most $\rho$ on the length sublevel of Section 10.5;
- for two contributing terms $p,q$ with the same starting class, distinct rational frames are at distance at least $(N\rho)^{-1}$ in the maximum of the column norms over the embeddings;
- if the frames and reductions of $p,q$ agree, $p^{-1}q$ belongs to the congruence unipotents fixing the frame; consequently, if the cutoff is nonnegative and its translates by the class unipotent group sum to one, each such fibre has total weight at most one.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

In rational frame coordinates take a reduced cutoff, supported where
the entries above the diagonal in the Gram--Schmidt coefficient matrix,
before archimedean rescaling, belong to a residue domain for
$M\mathcal O_E$ of sup radius $b^{26}$. At indices $a<j$ rescaling
multiplies the entry by $s_{vj}/s_{va}$ of modulus at most one.
The successive orthogonal residuals of $y_v^{-1}F$ have length at
most the Bessel length: the residual norms are unchanged by the
unitriangular action on the flag, and each is bounded by the norm of
the corresponding column after such a move. In normalized coordinates
$\|(wy_v)^{-1}\|=\|wy_v\|$ by $J$-unitarity. Thus each frame vector
has norm at most $n b^{26}\ell(y_v)\le b^{27}\ell(y_v)$.
On the length sublevel in §10.5 this is at most $\rho$.
For two contributing terms $p,q$ with the same starting class,
apply Lemma F.1 to $p^{-1}q$ at $p^{-1}y$.
The relative term is integral between the two ending class bases since
the original finite matrices are invertible integral. Distinct rational
frames therefore have distance at least $(N\rho)^{-1}$ in the maximum
of the column norms over the embeddings.

If the frames and reductions agree, $p^{-1}q$ fixes $F$ and has
trivial finite reduction in the moved bases. Its component on
$X^\perp/X$ for $X=\langle e_i\rangle$ fixes $z$, hence acts on
$X_0$ by an isometry. The fitted level restricts on this definite
factor to the source level: the middle component on the quotient of
a principal congruence element lies in this level. It follows that
the ending representatives define the same source double coset.
Freeness at that level now makes the rational definite component
the identity. Thus the relative term belongs to the congruence
unipotents fixing the frame. Fixing one term in a fibre, every other
term gives a distinct such unipotent by taking the relative element.
For a cutoff whose translates by the class unipotent group sum to one,
nonnegativity bounds the weight of this fibre by one.
