---
type: proposition
title: "The compressed Gram determinant (corollary)"
status: draft
source:
  kind: "original"
  location: "sections/denominators.tex, lines 377-392 (\\label{cor:original-level-gram})"
depends_on: ["denominator_on_original_level", "text_compression_to_a_gram_determinant"]
uses_definitions: ["def_auxiliary_pairs_and_cuts", "def_denominator_constants", "def_split_tests"]
tags: ["grh-manuscript", "sec-denominators"]
manuscript_label: "cor:original-level-gram"
---

\label{cor:original-level-gram}
Let \(Z=Z_{j,\xi}\) be the rank-\(r\) cut and let \(B\colon \mathcal T\to V\)
be a linear map from the tables with their given Weyl products.
Write \(h=h_j\) for the hook integer of those products. Suppose
\(B^*|_Z\) is injective and \(BB^*Z\) satisfies
\eqref{eq:fit-split-test}. Suppose also that, for each embedding
\(\phi\colon \C\hookrightarrow\C_\ell\), \(B\zeta\) is integral at \(\phi\)
whenever the conjugate coordinates of \(\zeta\) in every table
component belong to the Weyl lattices transported at
\(\phi\circ\mathrm{conj}\). Under the hypotheses of
Proposition~\ref{prop:original-level-denominator},
\begin{equation}\label{eq:compressed-gram}
\left|\iota\det\bigl(h\operatorname{pr}_ZBB^*|_Z\bigr)\right|_\ell
\le\exp(d_ZrB_\ell\log\ell).
\end{equation}

## Proof

*Transcribed from the proof environment, sections/denominators.tex lines 394-456.*

Write \(G\) for the rational Weyl Gram matrix of one table
component and \(F\) for the matrix of Fischer products of its
integral basis of minor products \(q_i\). We recall the normalization
\(GF=hI\). If \(P\) is the product of the highest-weight minors,
the defining kernel of \(G\) is \(P(Y^{\mathsf t}X)\).
The Fischer pairing of monomials \(X^\alpha,X^\beta\) is
\(\delta_{\alpha\beta}\alpha!\), so transposed substitutions
are adjoint and \(F\) is integral. The highest row-weight space
among these minor products is the line spanned by \(P\).
Indeed a filling of this weight must use the first \(i\) rows
in each column of height \(i\), successively in increasing order
of the rows. At \(Y=1\), evaluation sees just this weight,
and \(P(1)=1\). Thus the pairing of \(P\) with any basis
polynomial \(q\) is \(h\,q(1)\) for \(h=(P,P)_{\rm Fischer}\).
By transposed substitution, the pairing of \(P(Y^{\mathsf t}X)\)
with \(q(X)\) is \(h\,q(Y)\). Comparing coefficients in the
basis gives \(GF=hI\). Products over the archimedean factors
use the tensor product pairing and the product of these \(h\).

For each class \(c\), weak approximation in its unitary group
gives a rational transport \(\delta_c\) putting the finite
representative in the integral chart at all places over \(\ell\).
Indeed at those places the inverse of the representative belongs
to the open coset specifying the transport. Let \(C_c\) be the
weight action of \(\delta_c\). It preserves the Hermitian Weyl
product, as does its conjugate since \(G\) is real.
For a table component with this class and a coordinate \(i\),
let \(f_{c,i}\) have only that component nonzero, with conjugate
coordinates \(C_c^{-1}F e_i\), where \(e_i\) is the coordinate vector.
Then \(B f_{c,i}\) is integral at every \(\phi\) by the prescribed
property of \(B\). Unitarity and \(GF=hI\) give
\[
\langle f_{c,i},\zeta\rangle
=h\,\overline{(C_c\overline{\zeta_c})_i}.
\]
If several table components use the same class \(c\), use
one such functional in each component.

The functionals \(\langle f_{c,i},B^*z\rangle\) span \(Z^\vee\)
by injectivity of \(B^*|_Z\). Choose \(d_Z\) whose determinant
in any one basis of \(Z\) has maximal \(\iota\)-norm,
and let \(z_b\) be their dual basis. Replacing a row in
the chosen minor gives
\[
|\iota\langle f_{c,i},B^*z_b\rangle|_\ell\le1
\]
for every original functional. By the displayed identity,
the conjugate coordinates of \(hB^*z_b\) in every transported
component are integral at \(\iota\circ\mathrm{conj}\).
Consequently \(hBB^*z_b\) is integral at \(\iota\), and lies
in the split tests by hypothesis.

Take \(y_a=Bf_{c_a,i_a}\) and \(y'_b=hBB^*z_b\) in
\eqref{eq:tested-det}. By the definition of the dual basis,
\[
\langle y_a,\operatorname{pr}_Zy'_b\rangle
=\langle f_{c_a,i_a},B^*(h\operatorname{pr}_ZBB^*z_b)\rangle
\]
is the \(a,b\) matrix entry of
\(h\operatorname{pr}_ZBB^*|_Z\).
Taking determinants gives \eqref{eq:compressed-gram}.
