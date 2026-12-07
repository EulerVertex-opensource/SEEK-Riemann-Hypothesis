---
type: proposition
title: "Dimension and determinant consequences of the trace comparison"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix C.4, p. 74"
depends_on: [good_space_trace_equality]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_c_i_target_multiplicity, hypothesis_f7_trace_and_degree]
tags: [appendix, appendix_c_trace]
---
Under the hypotheses of the good-space trace equality: (a) $\dim M_s^g=\dim M_{s'}^g=d_T$ when one space is $Y_0$; (b) every $T\in\mathcal H$ has the same characteristic polynomial and determinant on the two good spaces; (c) good multiplicities of individual Hecke characters agree; (d) given the Rallis series with its normalization and convergence, the Rallis operators on $W_j$ and $Y_0$ are the action of a single Hecke element and have equal determinants on the good spaces.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Taking $T=1$ gives $\dim M_s^g=\dim M_{s'}^g=d_T$ when one of the
spaces is $Y_0$. Applying (C.1) to every power of $T$
and using Newton's identities gives equal characteristic polynomials
and equal determinants on the good spaces. For an individual Hecke
character, take the finite union of the joint eigencharacters on the
two principal spaces. For each other character choose a Hecke element
separating it from the selected one and rescale the difference with
its value at the other character to give values zero and one.
Multiplying the separating factors gives a common projector onto the
chosen eigenspace, using the simultaneous eigenspace decomposition
for the commuting normal spherical operators. Its trace is the good
multiplicity. Only the identity and the determinant comparison are
required in the applications just described.

For the latter, one must still identify the operators on the two
spaces with the action of a single Hecke element. Fix $j$ and
the tame character. In the convergent expression for the matrix
coefficients of the Rallis operator on principal forms each coset term
is a common scalar (the finite vacuum coefficient with its residue
cardinality normalization) times $\langle z,\pi(\gamma)y\rangle$,
with $\gamma$ supported off the chosen level places. Let $K^0$ be the
standard compact in the off-level group. Average $k\gamma$ over
$k\in K^0/(K^0\cap\gamma K^0\gamma^{-1})$. Compact openness gives a
finite quotient of cosets. This normalized spherical operator has the
same matrix coefficient as $\gamma$ on both spaces: $z$ and $y$ are
fixed there and the compact action is unitary. Thus each pair of
terms lies in the joint evaluation image of $\mathcal H$ in the two
endomorphism spaces, expressed in matrix-coefficient coordinates. That
image is a complex linear subspace of a finite-dimensional space, hence
closed. Taking sums preserves membership. The common residue cardinality
multiplying the normalized series restores the two Rallis operators.
Their determinants on the good spaces therefore coincide by
(C.1). This step uses the Rallis series with its specified
normalization and convergence. The analytic identity relating that
operator to the adjoint times the lift is a separate hypothesis in the
chain argument.
