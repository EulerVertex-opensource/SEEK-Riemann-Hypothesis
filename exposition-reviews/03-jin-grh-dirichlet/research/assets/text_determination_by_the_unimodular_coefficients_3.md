---
type: proposition
title: "Determination by the unimodular coefficients (part 3)"
status: draft
source:
  kind: "original"
  location: "sections/comparison-coefficients.tex, lines 211-347 (running text of the manuscript)"
depends_on: ["column_test_to_locally_constant_tests", "determination_by_unimodular_coefficients", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_element_varpi", "def_haar_measures_on_unitary_groups", "def_hermitian_spaces_x_j_y_j"]
tags: ["grh-manuscript", "sec-comparison-coefficients"]
---

The assertions established in this passage of the running text (`sections/comparison-coefficients.tex, lines 211-347 (running text of the manuscript)`, under the heading “Determination by the unimodular coefficients (part 3)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/comparison-coefficients.tex, lines 211-347 (running text of the manuscript).*

\paragraph{The standard columns and their Fourier projections.}
At the selected halves put \(s=D^\flat\) in the integral
frame and \(p_s(Y)=1_{\{Y\ {\rm integral}\}}\chi^{-1}(\det sY)\).
Let \(L=D\) on these halves and choose the dual coordinate
row \(s'\) with \(s'L=1\) and \(s'K=0\), where \(sK=1\).
Both \(s,s'\) and the frames \(K,L\) are integral.
For the paired integrals, right translation by
\(a^{-1}\in\mathrm{GL}(X)(E_w)\) replaces the column datum by
\(Y\mapsto\Psi(aY)\), up to a common determinant scalar.
For nonintegral \(a\),
use the full local character
\[
\chi_N(t)=\prod_{w\in S}\nu_w^{\rm bc}(t_w)|t_w|_w^{N/2},
\qquad N=\dim X .
\]
On integral units it agrees with \(\chi\).
The square-block averages use \(\chi_N(\det)\) and
integral stabilizers of volume one. For a primitive-supported
function at a full-rank \(Y\), the average is its value
at \(Yh\), multiplied by \(\chi_N(\det h)\), where \(h\)
is any basis change making the columns primitive in the
lattice. All such \(h\) form one right integral coset.
The row description is identical with left basis changes.
For \(X_0=x(k),Y=y(k)\), the complementary block identity
therefore gives the matching relation on these averages at
every \(k\in\mathrm{GL}(X)(E_w)\). Under
\(\Psi(Y)\mapsto\Psi(aY)\) the matching row changes by
\(\Phi(X_0)\mapsto\chi_N(\det a)^{-1}\Phi(X_0a^{-1})\).
This follows by replacing \(k\) by \(ak\) in the relation.
The row integral factors through its square-block averages,
by unfolding over the finite receiver and changing variables
by the square-block group. In fact a compact full-rank
support is covered by finitely many cosets of changes of
basis making its matrices primitive. Translate each piece
to the primitive matrices. The determinant multiplier of
the Weil action cancels the averaging character. Thus
the difference is well defined on the span of the column
translates. For determinant-one shears its covariance has
scalar one. These statements apply to a product of the
selected local fields and the associated conjugate components.

The bordered coefficient for any adapted additional plane
has the radical invariance of
Lemma~\ref{lem:exchange-fourier-determination} for the
standard column. At a point \(Y_0\) fixing \(D\) at the
selected pairs, the rank-one left translations act on the
datum by \(Y\mapsto Y+UaY\), with \(U=Y_0^{-1}u\),
\(sU=0\) and \(aU=0\). The translations
\(Y\mapsto Y+U z sY\) already preserve the bordered
coefficient on every datum: they are the first-row
central translations for \((u\ D)\), and their trace
against the bordered index is zero. In the average of the
standard function over \(z=aH\), \(H\) integral of size
\(\dim(X)\) by \(b\), replace \(H\) by \(H+Y_1(sY)^{-1}\).
Here \(Y_1\) is any integral element of
\(\{Y+U z sY\}\) on which \(p_s\) is nonzero.
Such an element, if it exists, has \(sY\) a unit matrix
and \(aY_1=aY\). This translation preserves probability
Haar measure on the integral matrices and changes the
argument of \(p_s\) by \(UaY\). When there is no such
element, both averages vanish. The averages are finite
linear combinations by local constancy and compact
support. This proves the required radical invariance,
also for the opposite plane.

For a coefficient functional \(\Lambda\) at a point with
the original \(D\)-frame fixed at \(S\), set
\[
p_z(Y)=p_s(Y+Lz sY).
\]
Use the inverse central translation at \(z\).
Then \(\Lambda(p_z)=\psi_0(\tr(Cz))\Lambda(p_0)\), where
\(C=\delta^{-1}T\) on the chosen halves. In particular,
if \(\Lambda(p_0)\ne0\), then \(C\) is integral there:
\(p_z=p_0\) for integral \(z\).
Take the sum of \(p_{\varpi^{-1}\widetilde r}\) weighted
by \(\chi^{-1}(\det r)\) over the residue matrices \(r\),
and call it \(P\). Its coefficient is the matrix Gauss
sum at the reduction of \(C\) times \(\Lambda(p_0)\).
Thus only coefficients with \(C\) unimodular at every
chosen place can contribute.

At each selected half write \(A=-\varpi^{-1}sY\).
A nonzero term of \(P(-\varpi^{-1}Y)\) requires \(A\)
invertible over \(\OO_w\) and
\(Y-L\widetilde r A\in\varpi M_{\dim(X),b}(\OO_w)\).
Then \(Y\) is integral and \(s'Y\equiv rA\) determines the
unique residue \(r\). The product of its two characters is
\(\chi^{-1}(\det s'Y)\). Thus \(P(-\varpi^{-1}Y)\) is
\(p_{s'}(Y)\) times the indicator of this support.
At \(Y=L-\varpi K\) the term \(r=1\) occurs. The
proof of Lemma~\ref{lem:exchange-column-tests}, with
\(s'\) in place of \(s\), also spans the primitive
test functions from this weighted standard function.
The extra weight occurs in the nonnegative integral
on the right and is positive at \(L-\varpi K\).

Together these arguments give the following criterion.
It suffices to match the two integrals for the standard
column at the \(T\)-coefficients where the finite frame
action makes \(\delta^{-1}T\) unimodular everywhere.
Indeed for the function \(P\), the coefficients at an
element supported off the selected pairs vanish if
\(T\) is singular or if \(\delta^{-1}T\) is nonunimodular
at a chosen half. For the other indices the preceding
lemma propagates the asserted equalities at unimodular
indices. Compact Fourier inversion then kills the difference
at these elements. Weak approximation gives density of
their rational translates in \(U(X)(\A)\): use the Cayley
parametrization of a dense open set to approximate the
components at infinity and the selected split pairs.
Finally finite covariance and the spanning argument
apply to every partner datum. In the rank-zero small
space there is no column integral or nontrivial coefficient
to test. The same criterion then consists of the single
coefficient with empty frame.

For the nonempty frame, unimodularity is a useful
restriction on the rational Gram matrix \(j_E^{-1}T\).
If its real signatures agree with those of the prescribed
small receiver, the finite frame action and unimodularity
give local isometries by the unimodular lattice
classification in Section~\ref{sec:hermitian-spaces}.
Landherr's local--global principle then gives a rational
isometry \cite[p.~247]{LandherrHermitian}. At a point
preserving \(D\) up to a frame action, change the rational
basis of \(D\) by this isometry. The coefficient becomes
the one at the Gram matrix of the small receiver. Its
finite coefficient is computed with an integral
orthonormal frame, since the transformed Gram is in
the same unimodular lattice class. Hence only the
coefficient at that rational form, and the vanishing
for the other real signatures, are needed in the
unimodular comparison.
