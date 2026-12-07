---
type: proposition
title: "Bessel integrals at the real places (part 3)"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 422-447 (running text of the manuscript)"
depends_on: ["real_peak_supplier"]
uses_definitions: []
tags: ["grh-manuscript", "sec-real-cell"]
---

The assertions established in this passage of the running text (`sections/real-cell.tex, lines 422-447 (running text of the manuscript)`, under the heading “Bessel integrals at the real places (part 3)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

The hypotheses on the discrete-series coefficient used for the
cutoff are as follows. Let \(\psi_0\) be the diagonal coefficient of a
unit lowest-type vector, with formal degree \(d>0\). Its reproducing
idempotent for convolution is \(e=d\psi_0\). Suppose \(Y\) is a bounded
continuous Bessel function of the specified type, \(Y*e=Y\), with a
point \(x\) satisfying \(\sigma(x)\le b^{5n}\) and \(Y(x)\ne0\).
The right convolution is \((Y*e)(y)=\int_G e(t^{-1})Y(yt)\,dt\).
Put \(M=8r^2+1\). For every \(y\) the peak estimates are
\begin{equation}\label{eq:real-peak-input}
\begin{aligned}
\|Y(y)\|&\le\int_{\mathsf U H_0}|\psi_0(x^{-1}sy)|\,ds,\\
\int_{\mathsf U H_0}(2/\|x^{-1}sy\|)^M\,ds
&\le b^\eta\|Y(x)\|.
\end{aligned}
\end{equation}
Here and below \(ds=du\,dh\) in the graph of the
unitary type and character. Suppose also that
\begin{equation}\label{eq:real-decay-input}
|\psi_0(t)|\le(2/\|t\|)^{2M+j}\quad(j=0,\ 3r^3 f),\qquad
\eta+99r^2\le r^3.
\end{equation}
Proposition~\ref{prop:real-peak-supplier} supplies the two inputs.

## Proof

*Transcribed verbatim: sections/real-cell.tex, lines 422-447 (running text of the manuscript).*

\subsubsection{The Bessel cutoff}

The hypotheses on the discrete-series coefficient used for the
cutoff are as follows. Let \(\psi_0\) be the diagonal coefficient of a
unit lowest-type vector, with formal degree \(d>0\). Its reproducing
idempotent for convolution is \(e=d\psi_0\). Suppose \(Y\) is a bounded
continuous Bessel function of the specified type, \(Y*e=Y\), with a
point \(x\) satisfying \(\sigma(x)\le b^{5n}\) and \(Y(x)\ne0\).
The right convolution is \((Y*e)(y)=\int_G e(t^{-1})Y(yt)\,dt\).
Put \(M=8r^2+1\). For every \(y\) the peak estimates are
\begin{equation}\label{eq:real-peak-input}
\begin{aligned}
\|Y(y)\|&\le\int_{\mathsf U H_0}|\psi_0(x^{-1}sy)|\,ds,\\
\int_{\mathsf U H_0}(2/\|x^{-1}sy\|)^M\,ds
&\le b^\eta\|Y(x)\|.
\end{aligned}
\end{equation}
Here and below \(ds=du\,dh\) in the graph of the
unitary type and character. Suppose also that
\begin{equation}\label{eq:real-decay-input}
|\psi_0(t)|\le(2/\|t\|)^{2M+j}\quad(j=0,\ 3r^3 f),\qquad
\eta+99r^2\le r^3.
\end{equation}
Proposition~\ref{prop:real-peak-supplier} supplies the two inputs.
