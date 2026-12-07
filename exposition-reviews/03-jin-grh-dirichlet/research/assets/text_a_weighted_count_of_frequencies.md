---
type: proposition
title: "A weighted count of frequencies"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 238-285 (running text of the manuscript)"
depends_on: []
uses_definitions: []
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 238-285 (running text of the manuscript)`, under the heading “A weighted count of frequencies”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Set \(\ell_K(u)=u^K\min(1,u)^6\) for \(u>0\), with
\(K\ge0\). If \(B_0\ge1\) and \(|c_v|^{-1}\le|x_v|\le B_0\)
for complex \(c_v\ne0\) and real \(x_v\), then
\begin{equation}\label{eq:weighted-frequency}
\sum_{\substack{0\ne y\in E\\y\ {\rm integral\ off}\ S_f}}
\frac{I(y)^{K/2}}{D(y)^6}
\prod_{v\in\Phi}\ell_K\bigl(|c_v v(y)|^{-1}\bigr)
\le (b\operatorname{rd}_E)^{3f}
\prod_{v\in\Phi}\bigl(|x_v|^K(bB_0^2)^3\bigr) .
\end{equation}
Indeed \(I(y)^{1/2}\le\prod_v |v(y)|\) since \(y\) is
integral off \(S_f\). Also for \(u\ge0\),
\(\min(1,B_0/u)^6\le(2B_0^2/(1+u^2))^3\), with the left
side interpreted as \(1\) at \(u=0\). Hence each summand
is at most \(\mathcal H(y)^{-3}(2B_0^2)^{3f}\prod_v|x_v|^K\).
Summing the height bound and using \(400f\le b^2\) gives
\eqref{eq:weighted-frequency}.

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 238-285 (running text of the manuscript).*

\subsection{A weighted count of frequencies}

For \(y\ne0\) integral outside \(S_f\) write
\begin{align*}
I(y)&=\prod_{w\in S_f}|y|_w^{-1},&
D(y)&=N\bigl(\OO_E\cap y^{-1}\OO_E\bigr),\\
\mathcal H(y)&=D(y)\prod_{v\in\Phi}(1+|v(y)|^2).
\end{align*}
The finite absolute values use residue cardinalities and
\(D(0)=1\). The integral vectors of \(E(1,y)\) form a lattice
of real dimension \(2f\) and covolume
\(2^{-f}\sqrt{|D_E|}\mathcal H(y)\): the parameter lattice is
\(\OO_E\cap y^{-1}\OO_E\) and the complex length factor at \(v\)
is \((1+|v(y)|^2)^{1/2}\). A ball of volume exceeding \(2^{2f}\)
times this covolume contains a nonzero point by packing
half-radius balls modulo the lattice. The unit ball has volume
\(\pi^f/f!\), so there is a nonzero \(X_y\) of norm satisfying
\(\|X_y\|^{2f}\le (8f\operatorname{rd}_E)^f\mathcal H(y)\).
The \(X_y\)'s are distinct, and nonzero vectors in \(\OO_E^2\)
have norm at least one by the product formula. Packing
radius-\(1/2\) balls shows there are at most
\((5\cdot 2^j)^{4f}\) vectors of norm less than \(2^{j+1}\)
for \(j\ge0\). Thus the dyadic sum gives
\[
\sum_{y\in E}\mathcal H(y)^{-3}
\le (8f\operatorname{rd}_E)^{3f}
\sum_{X\in\OO_E^2\setminus\{0\}}\|X\|^{-6f}
\le (200f\operatorname{rd}_E)^{3f}.
\]

Set \(\ell_K(u)=u^K\min(1,u)^6\) for \(u>0\), with
\(K\ge0\). If \(B_0\ge1\) and \(|c_v|^{-1}\le|x_v|\le B_0\)
for complex \(c_v\ne0\) and real \(x_v\), then
\begin{equation}\label{eq:weighted-frequency}
\sum_{\substack{0\ne y\in E\\y\ {\rm integral\ off}\ S_f}}
\frac{I(y)^{K/2}}{D(y)^6}
\prod_{v\in\Phi}\ell_K\bigl(|c_v v(y)|^{-1}\bigr)
\le (b\operatorname{rd}_E)^{3f}
\prod_{v\in\Phi}\bigl(|x_v|^K(bB_0^2)^3\bigr) .
\end{equation}
Indeed \(I(y)^{1/2}\le\prod_v |v(y)|\) since \(y\) is
integral off \(S_f\). Also for \(u\ge0\),
\(\min(1,B_0/u)^6\le(2B_0^2/(1+u^2))^3\), with the left
side interpreted as \(1\) at \(u=0\). Hence each summand
is at most \(\mathcal H(y)^{-3}(2B_0^2)^{3f}\prod_v|x_v|^K\).
Summing the height bound and using \(400f\le b^2\) gives
\eqref{eq:weighted-frequency}.
