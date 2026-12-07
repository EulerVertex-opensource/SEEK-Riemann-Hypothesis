---
type: lemma
title: "Passing from one column test to locally constant tests"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 136-151 (\\label{lem:exchange-column-tests})"
depends_on: ["text_residue_measures_in_the_comparison_of_theta_kernels_3"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-comparison-exchange"]
manuscript_label: "lem:exchange-column-tests"
---

\label{lem:exchange-column-tests}
Let \(L\) be the product of the completions at the selected
split places, \(O\) its ring of integers, and \(\varpi\) a
tuple of uniformizers. Let \(\chi\) be a tame character on
\(O^\times\). For \(s\in M_{b,N}(O)\) and \(X\in M_{N,b}(O)\)
with \(sX=1\), set
\[
p_s(Y)=1_{\{Y\in M_{N,b}(O)\}}\chi^{-1}(\det(sY)).
\]
As before the character is zero on nonunits. The span of the
\(\mathrm{GL}_N(L)\)-translates of \(p_s\) contains every locally
constant function supported on primitive integral \(N\)-by-\(b\)
matrices that satisfies
\(\Psi(Yh)=\chi^{-1}(\det h)\Psi(Y)\) for \(h\in\mathrm{GL}_b(O)\).

## Proof

*Transcribed from the proof environment, sections/comparison-exchange.tex lines 153-176.*

By compactness there is \(c\) for which \(\Psi\) is
constant on the classes of integral matrices modulo
\(\varpi^c\). Put
\(D=Xs+\varpi^{-c}(1-Xs)\). Its inverse is integral. Use
probability Haar measure on \(K=\mathrm{GL}_N(O)\).
When \(p_s(DkY)\ne0\), the matrix \(A=skY\) is invertible integral,
and \(kY-XA\) belongs to \(\varpi^c M_{N,b}(O)\). Thus \(Y\) is
primitive. Local constancy and right covariance give
\(\Psi(k^{-1}X)=\Psi(YA^{-1})=\chi(\det A)\Psi(Y)\). Hence
\[
\int_K \Psi(k^{-1}X)p_s(DkY)\,dk
= \Psi(Y)\int_K|p_s(DkY)|\,dk .
\]
The right hand integral is constant for primitive \(Y\), since
such frames are conjugate by \(K\) and the integral is right
invariant in \(k\). At \(Y=X\) it is positive because
\(DX=X\) and \(sX=1\). On nonprimitive \(Y\) the displayed
identity is zero on both sides. The integrand on the left is
locally constant in \(k\), uniformly on its compact matrix
support. The integral is consequently a finite linear
combination of the indicated translates. Division by the
positive constant proves the assertion.
