---
type: proposition
title: "The determinant polynomials in the exchange"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 279-301 (running text of the manuscript)"
depends_on: ["complementary_blocks_over_residue_ring"]
uses_definitions: []
tags: ["grh-manuscript", "sec-comparison-exchange"]
---

The assertions established in this passage of the running text (`sections/comparison-exchange.tex, lines 279-301 (running text of the manuscript)`, under the heading “The determinant polynomials in the exchange”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Let \(W\) have signature \((p+a,q)\), and let \(U\) have
signature \((p,q)\) and rank \(b=p+q\). Write \(V=I_a\),
\(N=a+b\), and suppose \(a=b+2d\), \(d\ge0\), \(N\ge2q+2\).
The \(q\) negative coordinates on \(W\) and \(U\) are ordered
in the same way. Use a fixed matching of the \(a+b\) finite
coordinates in the sense of Lemma~\ref{lem:exchange-finite-partners}.
At each real place \(\tau\), prescribe \(d_\tau\) matrices
\(E_{\tau k}\) of size \(p\) by \(p+a\). For \(X\) the
positive variable block on \(\operatorname{Hom}(W,V)\), let
\(P_V\) be the product of the determinants of the square
matrices obtained by stacking \(E_{\tau k}\) above \(X_\tau\).
On \(\operatorname{Hom}(U,W)\) put
\begin{equation}\label{eq:exchange-matched-polynomial}
P_U=\prod_\tau
\det(Y_{\tau,--})^{d_\tau+N-2q}
\prod_{k=1}^{d_\tau}\det(E_{\tau k}Y_{\tau,++}).
\end{equation}
In particular \(Y_{\tau,++}\) has \(p\) columns.
An empty determinant in this formula is one.

## Proof

*Transcribed verbatim: sections/comparison-exchange.tex, lines 279-301 (running text of the manuscript).*

\subsection{The determinant polynomials in the exchange}
\label{sec:exchange-polynomials}

Let \(W\) have signature \((p+a,q)\), and let \(U\) have
signature \((p,q)\) and rank \(b=p+q\). Write \(V=I_a\),
\(N=a+b\), and suppose \(a=b+2d\), \(d\ge0\), \(N\ge2q+2\).
The \(q\) negative coordinates on \(W\) and \(U\) are ordered
in the same way. Use a fixed matching of the \(a+b\) finite
coordinates in the sense of Lemma~\ref{lem:exchange-finite-partners}.
At each real place \(\tau\), prescribe \(d_\tau\) matrices
\(E_{\tau k}\) of size \(p\) by \(p+a\). For \(X\) the
positive variable block on \(\operatorname{Hom}(W,V)\), let
\(P_V\) be the product of the determinants of the square
matrices obtained by stacking \(E_{\tau k}\) above \(X_\tau\).
On \(\operatorname{Hom}(U,W)\) put
\begin{equation}\label{eq:exchange-matched-polynomial}
P_U=\prod_\tau
\det(Y_{\tau,--})^{d_\tau+N-2q}
\prod_{k=1}^{d_\tau}\det(E_{\tau k}Y_{\tau,++}).
\end{equation}
In particular \(Y_{\tau,++}\) has \(p\) columns.
An empty determinant in this formula is one.
