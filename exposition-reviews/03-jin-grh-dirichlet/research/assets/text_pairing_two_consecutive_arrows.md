---
type: proposition
title: "Pairing two consecutive arrows"
status: draft
source:
  kind: "original"
  location: "sections/seesaw.tex, lines 698-804 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["def_angular_character_upsilon", "def_class_sum_products_and_integral_lattice", "def_definite_weights", "def_hermitian_spaces_x_j_y_j", "def_split_prime_pi_n"]
tags: ["grh-manuscript", "sec-seesaw"]
---

The assertions established in this passage of the running text (`sections/seesaw.tex, lines 698-804 (running text of the manuscript)`, under the heading “Pairing two consecutive arrows”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:paired-arrow-evaluation`.

## Proof

*Transcribed verbatim: sections/seesaw.tex, lines 698-804 (running text of the manuscript).*

\subsection{Pairing two consecutive arrows}
\label{sec:paired-arrow-evaluation}

Consider the two arrows out of \(Y_j\) for even \(j\).
The first finite Hom space is taken to its adjoint
with the first target form negated. Let \(T,T'\) be
the two string maps. In the resulting sum of target
spaces the frequency is \((T^*,T')\).
For string lengths \(2u+1,2u,2u-1\), taking the adjoint
with the antidiagonal Gram matrices increases the index by
one. The coefficients of \(T^*\) are \(c_{\rm st},1\) on
the two halves of the middle string. Those of \((T')^*\)
are \(1,-Nc_{\rm st},c_{\rm st}\) before, at, and after
the middle of the last string. Hence, for \(0\le i<2u\),
\[
TT^*e_{2u,i}=(T')^*T'e_{2u,i}=
\begin{cases}
-Nc_{\rm st}^2e_{2u,u},&i=u-1,\\
c_{\rm st}e_{2u,i+1},&i<2u-1,\ i\ne u-1,\\
0,&i=2u-1.
\end{cases}
\]
The shift by one position lowers the grade by two, and
\(-TT^*+(T')^*T'=0\).
The adjoint in the first component preserves degree,
since the forms pair opposite grades.
The product of the two theta evaluations is the theta
evaluation of their tensor under this scaled adjoint.
The comparison constant in this identification is
fixed by the vacuum. Averaging over the positive
degree spaces gives the zero term on the combined
space. On the first unipotent the Heisenberg character
of \(T(u-1)\) cancels the character of the incoming
period. On the middle unipotent the two frequencies
are \(T^*u,T'u\), so their phases cancel by the
displayed isotropy. The remaining degree-zero
displacement has values in the isotropic line
\(E(z+z'')\) of the two middle vectors. In fact the
grade-one vector of the middle string maps to
\(c_{\rm st}(z+z'')\), and the coefficient is the
corresponding row of \(u-1\) on \(X_{j+1}\).
This row is additive on the unipotent and is
surjective, as seen by the Eichler transvection
using that grade-one vector and any prescribed
dual row on \(X_{j+1}\). Integration along it is
exactly the further zero term removing that plane.
At the last pair the middle string is empty.
There the vector \(z/\pi_N\) becomes the additional
unit vector of \(X_m\).

For the character factor, write \(2u+1\) for the
first string length, and \(\delta_i\) for the
determinants on the three definite spaces of the pair.
On the positive degree subspace in the combined
Hom space the determinant is
\((\delta_0\delta_2)^u\delta_1^{-p'}\), where \(p'\)
is the number of positive-grade target vectors.
The zero term contributes the inverse of its
\(\upsilon\)-value. In the middle pairs \(p'=2u-1\)
and removal of the plane contributes \(\upsilon(\delta_1)\).
In the last pair \(p'=u=0\).
These factors cancel the rank shifts \((u,-2u,u)\)
between the original and definite characters after
including the scaled-adjoint factor. The norm-one
determinants carry no absolute-value factor. In finite
coordinates the order of evaluation is translation
by the frequency \(\alpha^{-1}(T^*,T')\), taking the
two zero terms, and then applying the inverse tensor
identification.

On the definite spaces the resulting real functional is
a linear functional on the composed definite lifts.
For polynomial real data this follows by separating
the two sets of variables and applying Schur
orthogonality. The Cauchy decomposition for polynomials
on rectangular matrices is multiplicity free. The
part of the polynomial in the prescribed compact
types is a linear combination of Schur matrix entries.
Its integral gives the corresponding coefficient of
the two Schur matrices of jets, in the order of the
two arrows. At every finite tuple the compact
integration is continuous in the real Fock vector.
Polynomials are dense. For the passage to arbitrary
real data, take the image of the dual of the fixed
finite-dimensional definite coefficient space under
evaluation on all finite tuples, columns and test
vectors, for all \(\vartheta\). This image is closed for
pointwise convergence, by evaluation at a finite set
of coordinates separating the image. Thus one linear
functional works simultaneously in these evaluations.
The coefficient description extends to the evaluated
real vector. It is independent of \(\vartheta\), since
all the twists have the same real weight. At the
last step compact averaging is an intertwiner for
restriction along \(U(Y_m)\hookrightarrow U(X_m)\).
The column rule of Section~\ref{sec:hermitian-spaces}
interlaces the weights, so the intertwiner is a
scalar times the specified branching map. The factor
\(\prod_v v(\bar\pi_N)^{-q_v}\) is included in
this restriction. The highest-vector coefficient identifies
the analytic definite form with its Weyl-valued algebraic
form: the compact orbit of the highest vector spans its
irreducible representation, so these coefficients determine
the whole value. Integrating with compact volume one
therefore gives the finite class-sum pairing with the
same restriction map.
