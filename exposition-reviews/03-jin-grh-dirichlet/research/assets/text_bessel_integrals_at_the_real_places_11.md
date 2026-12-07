---
type: proposition
title: "Bessel integrals at the real places (part 11)"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 757-794 (running text of the manuscript)"
depends_on: ["real_cutoff_estimates"]
uses_definitions: []
tags: ["grh-manuscript", "sec-real-cell"]
---

The assertions established in this passage of the running text (`sections/real-cell.tex, lines 757-794 (running text of the manuscript)`, under the heading “Bessel integrals at the real places (part 11)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

The proof uses the following right-derivative bounds for the same
reproducing function as in Lemma~\ref{lem:real-cutoff}.
If \(D_w W\) is the right derivative indexed by a word \(w\) in
complexified matrix units and \(|w|\le2n^2\), then
\begin{equation}\label{eq:real-derivative-Schur}
\int_{\mathsf U\backslash G}
\left\|\int a(y)D_wW(ty)\,dy\right\|^2d\dot t
\le P^{2|w|}\frac{|I|}{d}\int |a|^2\,dy
\end{equation}
for \(P\ge(r+1)^4(L+r+1+2n^2)\).
Indeed, in the right translation representation the idempotent
\(e\) projects onto the line of the unit lowest-type vector
\(v_0\) in each copy of the discrete series \(\pi\).
Thus \(W\) in this isotypic Hilbert sum has the form
\(v_0\otimes u\) with \(\|u\|^2=|I|\). Writing
\(v_w=d\pi(w)v_0\), the derivative has the form \(v_w\otimes u\).
By Schur orthogonality and Cauchy--Schwarz, for any vector \(h\)
in the discrete series,
\[
\left|\int a(y)\langle\pi(y)v_w,h\rangle\,dy\right|^2
\le \frac{\|v_w\|^2\|h\|^2}{d}\int |a|^2\,dy.
\]
Multiplication by \(\|u\|^2\) gives
\eqref{eq:real-derivative-Schur} once \(\|v_w\|^2\le P^{2|w|}\).
The compact weights in degree \(j\) differ from a lowest-type
weight by at most \(j\) in each coordinate. The compact Casimir
is therefore bounded by \(r(L+r+j)(L+2r+j)\), while the full
Casimir is bounded below by \(-r^3/4\).
Using \(E_{ab}^*=\epsilon_a\epsilon_b E_{ba}\), the sum of the
squared norms of the matrix-unit derivatives is bounded by
twice the compact Casimir plus \(r^3/4\).
Cauchy--Schwarz yields the bound
\((r+1)^4(L+r+1+j)\) for the operator norm of one matrix-unit
derivative on degree \(j\) vectors. Iterating proves the assertion.

## Proof

*Transcribed verbatim: sections/real-cell.tex, lines 757-794 (running text of the manuscript).*

\subsubsection{A mean square on one open cell}

The proof uses the following right-derivative bounds for the same
reproducing function as in Lemma~\ref{lem:real-cutoff}.
If \(D_w W\) is the right derivative indexed by a word \(w\) in
complexified matrix units and \(|w|\le2n^2\), then
\begin{equation}\label{eq:real-derivative-Schur}
\int_{\mathsf U\backslash G}
\left\|\int a(y)D_wW(ty)\,dy\right\|^2d\dot t
\le P^{2|w|}\frac{|I|}{d}\int |a|^2\,dy
\end{equation}
for \(P\ge(r+1)^4(L+r+1+2n^2)\).
Indeed, in the right translation representation the idempotent
\(e\) projects onto the line of the unit lowest-type vector
\(v_0\) in each copy of the discrete series \(\pi\).
Thus \(W\) in this isotypic Hilbert sum has the form
\(v_0\otimes u\) with \(\|u\|^2=|I|\). Writing
\(v_w=d\pi(w)v_0\), the derivative has the form \(v_w\otimes u\).
By Schur orthogonality and Cauchy--Schwarz, for any vector \(h\)
in the discrete series,
\[
\left|\int a(y)\langle\pi(y)v_w,h\rangle\,dy\right|^2
\le \frac{\|v_w\|^2\|h\|^2}{d}\int |a|^2\,dy.
\]
Multiplication by \(\|u\|^2\) gives
\eqref{eq:real-derivative-Schur} once \(\|v_w\|^2\le P^{2|w|}\).
The compact weights in degree \(j\) differ from a lowest-type
weight by at most \(j\) in each coordinate. The compact Casimir
is therefore bounded by \(r(L+r+j)(L+2r+j)\), while the full
Casimir is bounded below by \(-r^3/4\).
Using \(E_{ab}^*=\epsilon_a\epsilon_b E_{ba}\), the sum of the
squared norms of the matrix-unit derivatives is bounded by
twice the compact Casimir plus \(r^3/4\).
Cauchy--Schwarz yields the bound
\((r+1)^4(L+r+1+j)\) for the operator norm of one matrix-unit
derivative on degree \(j\) vectors. Iterating proves the assertion.
