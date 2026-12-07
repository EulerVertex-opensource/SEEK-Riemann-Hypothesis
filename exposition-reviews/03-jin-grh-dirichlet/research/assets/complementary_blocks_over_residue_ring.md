---
type: lemma
title: "Complementary blocks over the residue ring"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 47-72 (\\label{lem:exchange-finite-partners})"
depends_on: ["text_residue_measures_in_the_comparison_of_theta_kernels"]
uses_definitions: []
tags: ["grh-manuscript", "sec-comparison-exchange"]
manuscript_label: "lem:exchange-finite-partners"
---

\label{lem:exchange-finite-partners}
Let \(R=\OO_E/\mathfrak m\), with \(\mathfrak m\) supported on the
chosen halves of split pairs. Let \(\chi\) be a character of \(R^\times\),
extended by zero on nonunits. In \(R^{b+a}\) write \(x(k)\) for the
last \(a\) rows of \(k^{-1}\) and \(y(k)\) for the first \(b\) columns
of \(k\), for \(k\in\mathrm{GL}_{b+a}(R)\).
Call \(\Phi,\Psi\) a pair for \(\chi\) if they are supported on
these respective sets of matrices and satisfy
\[
\Phi(x(k))=\chi(\det k)\Psi(y(k)).
\]
Write \(X=(X_1\ X_2)\), \(Y=(Y_1\ Y_2)^{\mathsf t}\), with
the square blocks \(X_2,Y_1\) of size \(a,b\), respectively.
For a quotient map \(R\to R_0=\OO_E/\mathfrak n\) and a function
\(f\) on \(a\)-by-\(b\) matrices over \(R_0\), put
\[
\begin{split}
\Phi_f(X)&=\chi^{-1}(\det X_2)f\bigl(\overline{X_2^{-1}X_1}\bigr),\\
\Psi_f(Y)&=\chi^{-1}(\det Y_1)f\bigl(-\overline{Y_2Y_1^{-1}}\bigr),
\end{split}
\]
where the overline denotes reduction to \(R_0\), and each function
is zero if its displayed inverse is undefined. These functions
are a pair for \(\chi\).

## Proof

*Transcribed from the proof environment, sections/comparison-exchange.tex lines 74-87.*

For \(X=x(k)\), \(Y=y(k)\), the last rows of \(k^{-1}k\) give
\(X_1Y_1+X_2Y_2=0\). Multiplication of \(k\) on the left by
\(\left(\begin{smallmatrix}1&0\\X_1&X_2\end{smallmatrix}\right)\)
also gives \(\det X_2\det k=\det Y_1\), by taking determinants.
The two square blocks are therefore invertible together. When they
are invertible, \(X_2^{-1}X_1=-Y_2Y_1^{-1}\), and the two character
factors differ by \(\chi(\det k)\). When they are singular, both
sides vanish. Finally a matrix in the support of \(\Phi_f\) is
the last block of rows of the inverse of an element of
\(\mathrm{GL}_{b+a}(R)\), by completing above it with \((1\ 0)\).
A matrix in the support of \(\Psi_f\) is completed by adding
the last \(a\) standard columns. This proves the support assertions.
