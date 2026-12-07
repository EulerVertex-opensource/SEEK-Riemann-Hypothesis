---
type: lemma
title: "Integrality of the normalized CM theta function"
status: draft
source:
  kind: "original"
  location: "sections/derivatives.tex, lines 35-50 (\\label{lem:cm-integral-algebra})"
depends_on: ["text_the_normalized_cm_theta_function"]
uses_definitions: []
tags: ["grh-manuscript", "sec-derivatives"]
manuscript_label: "lem:cm-integral-algebra"
---

\label{lem:cm-integral-algebra}
At every embedding \(\iota\colon \C\hookrightarrow\C_p\), the
cubic \eqref{eq:cm-cubic} is integral with unit discriminant.
Put \(R=\OO_{\C_p}\) and regard the Taylor series at zero
as series over \(\C_p\) via \(\iota\). The ring
\(\mathcal A=R[[\phi]]\) is stable under \(d/dz\).
For \(\delta\in\OO_K\setminus\{0\}\), \(D=\delta\bar\delta\), and
\(\delta y\in\Lambda\),
\begin{equation}\label{eq:cm-translate-integrality}
(U_y\theta)(\bar\delta z)=\theta(z)^D V_y(z),
\qquad V_y\in\mathcal A .
\end{equation}
Writing \(\theta=\exp(-L)\), one has
\(L(0)=L'(0)=0\), \(L''=L_2+\xi\), and
\(\sqrt{-d}\,L_2\in R\).

## Proof

*Transcribed from the proof environment, sections/derivatives.tex lines 52-177.*

The complex curve has algebraic integral \(j\)-invariant
and hence potentially good reduction
\cite[Theorem~II.6.1]{SilvermanAdvanced}.
Over a finite extension giving good reduction and defining the
endomorphisms, these endomorphisms act on the smooth model.
The marked two-torsion point has nonzero reduction. At odd
primes this follows from the étaleness of the two-torsion.
At \(2\), the two idempotents of \(\OO_K/2\OO_K\) split the
finite flat two-torsion into rank-two groups. At least one
is étale. Two connected factors would each have a nonzero
tangent space in the special fiber, contrary to the
one-dimensional tangent space of the elliptic curve.
The marked point has nonzero component in the étale factor.
Move it to \((0,0)\) in an integral Weierstrass equation.
Then \(a_3=a_6=0\), and smoothness at that point gives
\(a_4\in R^\times\). A Weierstrass scaling by a fourth root
of \(a_4\) makes \(a_4=1\), and the shear of the second
coordinate by \(s\) times the first removes \(a_2\), with
\(s^2+a_1s=a_2\) in the scaled equation. These changes are
integral after extension. Two such normalized equations
with the same marked point have no coordinate translations,
and their scaling satisfies \(u^4=1\) by comparison of
the \(a_4\)'s. It follows that the particular equation
\eqref{eq:cm-cubic} has integral coefficients and unit
discriminant \(a_1^4-64\). At the origin \(\xi\) is a series
over \(R\) in \(\phi\), by the equation and its unit partial
derivative in \(\xi\). The last identity in \eqref{eq:cm-cubic}
now proves stability under differentiation.

For the integral estimate set
\(h(z)=\max(|\sigma(z)|_p,|\theta(z)|_p)\), evaluating absolute
values through \(\iota\). The two sections have disjoint
zero sets. The sigma addition formula gives
\(\sigma^2/\theta^2=\xi\) and
\(\theta^2/\sigma^2=\wp(z)-\wp(t_0)\). The duplication formula
for \(\sigma\) gives \(\sigma(2z)^2=\wp'(z)^2\sigma(z)^8\).
Using the shifted cubic and \(\wp(z)-\wp(t_0)=1/\xi\),
and then the duplication formula for the first coordinate,
gives
\[
\begin{split}
\sigma(2z)^2&=\sigma^2\theta^2
(4\theta^4+a_1^2\sigma^2\theta^2+4\sigma^4),\\
\theta(2z)^2&=(\theta^4-\sigma^4)^2 .
\end{split}
\]
All factors on the right are at \(z\). These homogeneous
polynomials of degree eight have no common zero at a
nonzero reduction of \((\sigma,\theta)/h\), where division
means rescaling by an element of absolute value \(h\).
Indeed where the second polynomial vanishes both normalized
coordinates are units and \(\xi=\pm1\) in the residue field.
The remaining factor is \(a_1^2\pm8\) up to a unit.
Both are units since their product is the discriminant.
Thus \(h(2z)=h(z)^4\). By the monic equation for
\(\phi\theta^3\) obtained from \eqref{eq:cm-cubic},
\(|\phi\theta^3|_p\le h^3\) on the entire curve.
Sections of degree \(u\) are spanned by
\(\theta^{u-2i-3j}(\sigma^2)^i(\phi\theta^3)^j\)
with \(j=0,1\) and \(2i+3j\le u\), by the pole orders at
\(t_0\). Every such section is bounded by a constant times
\(h^u\).

For an endomorphism \(a\ne0\) of degree \(D=a\bar a\),
write
\[
R_{a,y}(z)=
\frac{|\exp(-\pi(az\bar y+|y|^2/2)/
\operatorname{area}(\Lambda))|_p\,h(az+y)}
{h(z)^D}.
\]
If \(y\) is torsion, this has finite supremum. In fact,
raising each translated section in its numerator to
twice the torsion order makes it a section of the
corresponding power of the degree-\(D\) bundle. This
follows from the multiplier law for torsion translations
and the degree formula for pullback. For the latter,
the sign multiplier at \(\lambda\in\Lambda\) is
\(\exp(\pi i E(\bar\omega\lambda,\lambda))\), where
\(E\) is the integral alternating form of the lattice
and \(\omega=(1+\sqrt{-d})/2\). Both the Hermitian form
and \(E\) are multiplied by \(D\) under \(a\).
The section bound just proved applies. The duplication
identity and the translation exponent give
\[
R_{a,y}(z)^4=R_{a,y}(2z) R_{1,y}(2az+y).
\]
Taking suprema first at \(a=1\) and then at arbitrary \(a\)
gives \(R_{a,y}\le1\).

For \(a=\bar\delta\) and \(\delta y\in\Lambda\), the translated
pullback itself is a section of degree \(D\). Its multiplier
differs from that of the untranslated pullback by the
character at \(D(y/\bar\delta)=\delta y\), which is trivial
on \(\Lambda\). Hence the quotient in
\eqref{eq:cm-translate-integrality} is \(P(\xi)+\phi Q(\xi)\)
for polynomials \(P,Q\). At integral values of \(\xi\),
one has \(h=|\theta|_p\), so the quotient has absolute
value at most one at both points above \(\xi\).
For each residual \(\xi\) outside the zeros of
\(4\xi^3+a_1^2\xi^2+4\xi\), their \(\phi\)-coordinates
differ by a unit. The polynomial excluded here is nonzero
in every characteristic, since \(a_1\) is a unit at \(2\).
Subtracting the two evaluations bounds \(Q\), and then
\(P\), by one on these fibers. The residue field is infinite,
so the Gauss norm of each polynomial is at most one.
This proves \eqref{eq:cm-translate-integrality}.

The theta addition identity is
\[
\theta(z+w)\theta(z-w)
=\theta(z)^2\bigl(\theta(w)^2-\xi(z)\sigma(w)^2\bigr).
\]
Taking the coefficient of \(w^2\) gives \(L''=L_2+\xi\).
For \(a\in\OO_K\), \eqref{eq:cm-translate-integrality}
with \(y=0\) proves that
\(\exp(a\bar a L(z)-L(az))\) is an \(\mathcal A\)-unit
with constant coefficient one. Its logarithmic derivative
is in \(\mathcal A\). The difference of these derivatives
for \(\omega\) and \(\bar\omega\) has linear coefficient
\(\pm\sqrt{-d}\,L_2\), since their norms coincide and
\(\omega^2-\bar\omega^2=\sqrt{-d}\).
The linear coefficient of an element of \(\mathcal A\)
is integral since \(\phi'(0)=1\). This proves the last bound.
