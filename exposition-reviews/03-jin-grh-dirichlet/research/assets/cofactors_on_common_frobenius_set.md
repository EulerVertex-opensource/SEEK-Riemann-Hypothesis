---
type: lemma
title: "Cofactors on a common Frobenius set"
status: draft
source:
  kind: "original"
  location: "sections/denominators.tex, lines 216-243 (\\label{lem:denominator-cofactor})"
depends_on: ["spherical_roots_hecke_string"]
uses_definitions: ["assumption_galois_columns", "assumption_galois_rows", "assumption_galois_spherical_places", "def_prime_power_weights", "def_split_tests"]
tags: ["grh-manuscript", "sec-denominators"]
manuscript_label: "lem:denominator-cofactor"
---

\label{lem:denominator-cofactor}
Fix a lift with normalized representation
\(T\oplus\bigoplus_{i=0}^{t_{\rm in}-1}\epsilon^{-i}\), where \(T\)
is the twisted row. Suppose \(\gamma\) is cyclotomically
trivial and \(T(\gamma)=sI\) with \(|s|_\ell=1\). If
\(|s^j-1|_\ell=1\) for \(1\le j\le\dim T\), then each \(g\in G_E\)
has a translate \(\gamma^i g\), \(0\le i\le\dim T\), with an
open neighborhood on which \(\det(1-T)\) is a unit.

Consider a finite collection of competing systems whose
normalized characteristic polynomials are congruent to those
of this lift modulo the maximal ideal, and for which every
normalized Galois matrix has eigenvalue \(1\). At a split
spherical Frobenius in the neighborhood just described,
assume the coefficientwise comparison of
Section~\ref{sec:fit-galois} is strict modulo the maximal ideal
for each system in the collection. Each normalized Hecke
polynomial then has the factorization
\begin{gather*}
\iota(Q_{w,x})(X)
= A_{w,x}(X)\prod_{i=0}^{t_{\rm in}-1}(X-(Nw)^i),\\
A_{w,x}\in\OO_{\overline{\Q}_\ell}[X],
\qquad |A_{w,x}(1)|_\ell=1 .
\end{gather*}
In particular \(A_{w,x}\) has an integral scalar multiple
whose value at \(1\) is \(1\).

## Proof

*Transcribed from the proof environment, sections/denominators.tex lines 245-276.*

The image of a continuous representation of \(G_E\) is bounded.
Applying this to the positive and negative powers of any element
shows that all its eigenvalues are units. Let
\(\lambda_1,\ldots,\lambda_n\) be the eigenvalues of \(T(g)\).
For a fixed \(a\), at most one of the \(n+1\) reductions
of \(s^i\lambda_a\) equals \(1\), since the reductions of the
powers \(s^i\) are distinct. Hence for some \(i\) none equals
\(1\). The determinant at \(\gamma^i g\) is a unit, and
continuity gives the neighborhood.

At a Frobenius in that neighborhood let \(A_0\) be the
characteristic polynomial of \(T\) and let \(S_w\) be the displayed
monic string factor. The characteristic polynomial of the
lift is \(A_0S_w\), since the inverse cyclotomic character
takes the value \(Nw\) on geometric Frobenius. All the roots
\((Nw)^i\) are distinct in characteristic zero.
Lemma~\ref{lem:denominator-hecke-string} therefore gives \(S_w\)
as a divisor of \(\iota(Q_{w,x})\). The two coefficient
comparisons give
\(\|(A_{w,x}-A_0)S_w\|_{\rm G}<1\), where the Gauss norm
is the largest absolute value of the coefficients.
For nonzero polynomials, scaling each by a coefficient of
maximal norm gives two nonzero reductions. Their product
has nonzero reduction, which proves multiplicativity of
the Gauss norm. As \(\|S_w\|_{\rm G}=1\), we obtain
\(\|A_{w,x}-A_0\|_{\rm G}<1\).
The polynomial \(A_0\) is integral and \(A_0(1)\) is a unit.
Consequently \(A_{w,x}\) is integral and \(A_{w,x}(1)\) is a
unit as claimed. The argument works at each place of a common
Frobenius set because all comparisons were imposed there.
