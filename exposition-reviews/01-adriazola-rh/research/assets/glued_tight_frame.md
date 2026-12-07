---
type: lemma
title: "An integral tight frame for the gluing map"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, \"Integral comparison and conjugate norms\", pp. 45-46"
depends_on: [integral_pairing_bound]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_c_g_gluing_exchange]
tags: [part2_determinant, section11_lower_determinant]
---
For the negative Weyl shape with hook number $h=h_j$, the vectors $a_T=BF^te_T$ ($e_T$ a tensor basis vector) are integral, form a tight frame with frame operator $h_j^2I$, and satisfy $\|a_T\|^2\le h_j^2$; the conjugate squared norms remain at most $h_j^2$ after rational unitary translation. Placing these block by block gives an integral tight frame $(f_a)$ of the tuple space, taken at rational translates of the class representatives integral above $\ell$. Under the gluing integrality hypothesis (input G), which takes this frame to forms integral at both $\iota$ and $\bar\iota$ away from the modulus, the operator

$$
U_\vartheta v=\sum_aG_0\langle g_\vartheta f_a,v\rangle\, g_\vartheta f_a
$$
takes forms $v$ integral at $\iota,\bar\iota$ (away from the modulus) to forms integral there.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

In the tuple space take the integral tight frame $(f_a)$, at rational
translates of the class representatives integral above $\ell$.
Its frame operator is $h_j^2 I$; conjugated coordinates in the
translated Weyl lattice are integers. The gluing integrality hypothesis takes this
frame to forms integral at both $\iota$ and $\bar\iota$ away from
the modulus. The frame identity gives

$$
U_\vartheta v=\sum_a G_0
\langle g_\vartheta f_a,v\rangle\,g_\vartheta f_a .
$$
The factors $G_0$ clear the orders of the class stabilizers, so the
coefficients are integral for integral $v$ by the same local Weyl
pairing as (11.1). The output is integral.
The gluing-period identity also implies that $U_\vartheta$ takes
lifts to forms orthogonal to false lifts.

To construct the frame, let $h=h_j$ and use the filling matrix $F$
just described for the negative shape. Write $G_W=F^tF$.
Let $B_{ij}=b_i(\partial)b_j(0)$ be the integral Fock pairing of
the standard minor polynomials. Its normalization gives
$G_WB=h I$. Indeed substitution by $a$ and coefficient differentiation
are adjoint under transposition of $a$, so $B^tG_W$ commutes with
the Schur representation at every place. The tensor of its
irreducible highest weight modules is irreducible for the product
of the general linear groups. Schur's lemma therefore makes the
operator scalar. Evaluation at the highest polynomial, whose
differentiation pairing with itself is $h$ and whose kernel value
on the standard flag is $1$, fixes that scalar. The last
normalization is the definition of the hook number in the Fock
model. For a tensor basis vector $e_T$ take $a_T=BF^te_T$.
Then $a_T$ is integral and $G_Wa_T=hF^te_T$. Hence
$Fa_T=h\,\operatorname{pr}_{\operatorname{im}F}e_T$.
The projections of an orthonormal basis are a Parseval frame for
the image. Multiplication by $h$ gives frame constant $h^2$ and
$\|a_T\|^2\le h^2$.

If $a_T$ is a frame vector
and $u$ is a rational unitary translate with representation
$\pi(u)$, replace $a_T$ by
$\overline{\pi(u)^{-1}\overline{a_T}}$.
This is a unitary change of frame: the frame operator remains
$h_j^2 I$. Moving the conjugate coordinates back gives the
original integer vector. The Gram identity for the unitary
representation is rational in the coordinates and their
conjugates over the CM field, and remains valid at each
archimedean embedding. Since the original vector is integral,
the moved conjugate norms retain the bound $h_j^2$.
Independently place these vectors in each block of the finite
tuple space, with zero other blocks; summing the frame identity
blockwise gives the tuple tight frame.
