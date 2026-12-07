---
type: proposition
title: "Weights and measures"
status: draft
source:
  kind: "original"
  location: "sections/spaces.tex, lines 126-194 (running text of the manuscript)"
depends_on: []
uses_definitions: ["conv_measures_and_lift_normalization", "def_class_sum_products_and_integral_lattice", "def_comparison_scales", "def_denominator_constants", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j", "def_main_term_and_error_allowance", "def_nominal_order_and_labels", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-spaces"]
---

The assertions established in this passage of the running text (`sections/spaces.tex, lines 126-194 (running text of the manuscript)`, under the heading “Weights and measures”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/spaces.tex, lines 126-194 (running text of the manuscript).*

\subsection{Weights and measures}

Put \(h_2=r^8\), \(h=2h_2\), and \(w_j(v)=w_0(v)+jh\).
At each \(v\in\Phi\) start with \(r\) coordinates, numbered
\(0,\ldots,r-1\), and put
\[
\lambda_v(i)=
\begin{cases}
k/2-1-i,&i+1<k,\\
h_2-w_{i+2-k}(v),&i+1\ge k .
\end{cases}
\]
In the real frame of \(Y_j\), the negative coordinates in
this first block are those for which \(i-k-j\) is nonnegative
and even. There are \(\lfloor(m-j)/2\rfloor\) of them, the
negative index of the displayed rational form. The other
coordinates, in \(j\) blocks of size \(t\), are positive.
The doubled Harish-Chandra parameter has entries \(2\lambda_v(i)\)
in the first block and \(t-1-2w_a(v)-2u\) in position
\(0\le u<t\) of block \(1\le a\le j\), with \(1\) subtracted
from every entry when \(j\) is odd. These are the assigned
orderings of the real frames; the rational lattices above
do not use this ordering. In \(Y_0\), entries of opposite
sign coordinates in the undoubled parameter differ by at
least \(h\). Among the entries \(h_2-w_a(v)\) the distance
is at least \(h\), and their distance from the first
\(k-1\) entries is greater than \(h\), since \(a/x_1\)
grows faster than any fixed power of \(r\).

On a finite unitary group we give the lattice stabilizer
volume one. At a real place with signature matrix \(J\) of
rank \(n\), translate to the identity and take the
Lebesgue density in the skew-Hermitian coordinate \(J\,dg\).
The independent entries are the imaginary parts on the
diagonal and the real and imaginary parts above the
diagonal. We divide that density by
\(\prod_{a=1}^n 2\pi^a/(a-1)!\).
Indeed for \(J=1\) the map to the first column identifies
the quotient by \(U(n-1)\) with the unit sphere in
\(\C^n\). At the identity the independent first-column
entries give the Euclidean tangent density of that
sphere. Transitivity and the area of the sphere give
the product formula by induction on \(n\). This choice
therefore gives volume one on the compact group.
In a real signature frame it is the compact-dual
Haar normalization. In the coordinates
\[
g=(1+\tfrac12J^{-1}S)(1-\tfrac12J^{-1}S)^{-1}
\qquad (S^*=-S)
\]
the invariant density is obtained by multiplying by
\(|\det(1-\tfrac12J^{-1}S)|^{-2n}\). This follows by
differentiating the Cayley map and taking the real determinant
of \(T\mapsto B^*TB\) on skew-Hermitian matrices, which is
\(|\det B|^{2n}\) by singular-value decomposition.

We use the product of these measures and counting measure on
rational points. On a definite group with finite level \(K'\)
the volume of a class with stabilizer of order \(a_c\) is
\(\vol(K')/a_c\). Dividing the Petersson product by
\(\vol(K')\) gives the weights \(1/a_c\) on the classes.
If a Weyl-valued form is realized as a scalar coefficient
against a unit highest vector, compact Schur orthogonality
also divides its pointwise product by the Weyl dimension.
For this realization the Weyl class-sum product of
Section~\ref{sec:data} is therefore \(d_{\rm Weyl}/\vol(K')\)
times the scalar Petersson product. The finite level
factor in a theta integral is \(\vol(K')^{-1}\).
