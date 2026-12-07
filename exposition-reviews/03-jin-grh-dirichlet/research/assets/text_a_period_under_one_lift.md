---
type: proposition
title: "A period under one lift"
status: draft
source:
  kind: "original"
  location: "sections/seesaw.tex, lines 272-408 (running text of the manuscript)"
depends_on: ["text_the_two_energy_estimates"]
uses_definitions: ["def_element_varpi", "def_hermitian_spaces_x_j_y_j", "def_self_dual_lattices_on_y_j"]
tags: ["grh-manuscript", "sec-seesaw"]
---

The assertions established in this passage of the running text (`sections/seesaw.tex, lines 272-408 (running text of the manuscript)`, under the heading “A period under one lift”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

No passage of this text is cited by label elsewhere; it supplies steps used in the surrounding arguments.

## Proof

*Transcribed verbatim: sections/seesaw.tex, lines 272-408 (running text of the manuscript).*

\subsection{A period under one lift}

With source string grades \(s-1-2i\) and grade zero on \(X_j\),
use the string map \(T\) described below. For a target grading
\(d'\), the theta constant terms are indexed by the rational
matrices \(Z_1\) modulo the matrices of degree at least zero,
where the degree of entry \((b,a)\) is \(d'(b)-\deg(a)\).
We use the zero grading and the actual target grading.
In either sum, retaining the terms agreeing with \(T\) on
\[
\deg(a)>0,\qquad \deg'(b)<\deg(a)
\]
gives the same Fourier coefficient: average on the additive
quotient dual to just these entries, with the character at
\(T\). This comparison uses the grade-reversing adjoint
for the Hermitian forms.

We recall the two orbit calculations. Averaging on the
source unipotent eliminates a term unless its character
agrees with that of \(T\) on the subgroup preserving its
negative-degree entries. In detail, let \(v'\) be supported
in grades at least \(\max(1,2+\deg(a'))\).
If \(Z_1v'\) vanishes in target \(d'\)-grades at most
\(\max(\deg(a'),-1)\) and
\((Z_1)_{b,(a')^\vee}v'_c=0\) when \(d'(b)+\deg(c)\le0\),
the Eichler transformation using \(v'\) and the vector
dual to position \(a'\) changes \(Z_1\) by positive
degree, and it raises the source grades by at least two.
Varying its additive parameter gives, by nondegeneracy
of the adelic character,
\[
[(Z_1^*Z_1-T^*T)v']_{a'}=0 .
\]
This is the linear coefficient of the Heisenberg phase
for the transvection. Here the star is adjunction for
the two forms, and \((a')^\vee\) reverses the string.

For target grading zero use positive-grade source columns
and their duals in this test to obtain the Gram matrix of
the upper-half columns of \(T\). These columns of
\(Z_1\) are independent: in a relation choose the
nonzero coefficient of least grade, then use the
test at its successor down the string. The entry of
\(T^*T v'\) at that successor is a nonzero multiple of
the chosen coefficient. Rational Witt extension now
aligns the positive-grade columns with those of \(T\).
The stabilizer of the common-entry condition is exactly
the target Bessel group. To see this, descend in the
target string grades. The source column one grade
higher has a nonzero pivot in the target string and
only previously treated terms above it. The stabilizer
therefore fixes that target vector modulo the higher
grades. Unitarity supplies the opposite block and
the action on the definite quotient.

For the actual target grading, the negative-degree
entries from positive source grades are already fixed
by the common condition. For the remaining entries
descend from the bottom of the target string in the
order of increasing grade. To test \((b,a)\) with
\(\deg'(b)<\deg(a)\le0\), use the source column one
grade higher than the target pivot dual to \(b\), and
take \(a'=a^\vee\). Its image under \(Z_1\) has pivot
a nonzero multiple of the vector dual to \(b\), with
terms of higher degree. These other terms pair with
entries already shown to be zero in the lower target
grades of \(Z_1e_a\). The two support conditions on
the test hold by these same constraints. The identity
with \(T^*T\) thus fixes \(Z_{1,ba}=T_{ba}\).
Only the class of \(T\) survives this second expansion.
The orbit decomposition in the zero grading and
this single term in the actual grading give the
unfolding to the target Bessel quotient with the
constant term at \(T\). Rational invariance follows
from the covariance of this constant term. Its
unipotent character at the next step follows from
\(TT^*\) being the shift of the target string
with its next middle factors. At the start the shift
gives the Poincaré character since
\(j_E c_{\rm st}=-(g\varpi)^{-1}\).

Here absolute convergence can be checked before
passing between the two Fourier expansions. In the
integrable reproducing realization write \(E_0\) for
the mixed-model zero term, and \(\kappa\) for the
embedding of the complementary isotropic coordinates.
In an adapted frame a vacuum \(u\) has \(u(0)\ne0\).
The split vacuum factors, so
\(\|E_0\rho(z+\kappa t)u\|=|G_0(\pi z+t)|\), with
\(\pi\) the projection to the complementary coordinates
and \(G_0\) integrable. In fact the two factors here
are the real Gaussian and a finite integral-box
indicator. Take a compact neighborhood \(L'\) with
\(c'=\int_{L'}|u(-\kappa t)|\,dt>0\).
The reproducing identity
\(\int F(z)\rho(z)w\,dz=w(0)F\), applied with
\(w=\rho(\kappa t)u\) before taking the zero term, gives
\[
c'\|E_0\rho(\kappa\eta)F\|
\le \int |F(z)|\int_{\eta+L'}|G_0(\pi z+t)|\,dt\,dz .
\]
The overlap of the sets \(\eta+L'\) for rational \(\eta\)
is at most \(\#((L'-L')\cap E^{\dim t})\).
Thus the sum of the norms of the zero terms is bounded
by a constant times \(\|F\|_1\), and application of the
theta functional bounds the absolute Fourier sum.

The preceding Bessel quotient is compact, so the
incoming function and Weil translates over its
representatives are bounded. At a target point replace
its finite class and real frame by rationally
equivalent ones of bounded height in the following
sense. The vectors of Hermitian Euclidean length
less than one in its moved self-dual lattice span
an isotropic space, because their Hermitian pairings
are integral and have all complex absolute values
less than one. At each real place dilate this span
by two and the dual isotropic span by \(1/2\) in a
unitary frame, fixing the complement. The real
minimum \(\mu\) increases to at least
\(\min(2\mu,1/2)\). Indeed every vector previously
shorter than one lies in the expanded subspace.
After \(O(1+|\log\mu|)\) dilations the minimum
is bounded below. Mahler compactness now puts the
moved self-dual lattice in a compact set modulo
rational isometries. The matrices of each dilation
range over a fixed compact subset of the real groups.
Thus the relevant Weil operator norms are at most a
fixed power of the height defined by the reciprocal
first minimum, by continuity and submultiplicativity.
The rapidly decreasing automorphic test absorbs this
power in the integral on the target quotient.
These bounds permit the Fourier rearrangements and
Fubini on the two periods. At the initial Poincaré
step the absolute sum follows from the same cutoff
majorant used to unfold \eqref{eq:unfold}.
