---
type: proposition
title: "Bessel integrals at the real places (part 9)"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 666-700 (running text of the manuscript)"
depends_on: []
uses_definitions: ["def_automorphic_data"]
tags: ["grh-manuscript", "sec-real-cell"]
---

The assertions established in this passage of the running text (`sections/real-cell.tex, lines 666-700 (running text of the manuscript)`, under the heading “Bessel integrals at the real places (part 9)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Put \(Z(g)=F^*JgF\), and write \(D_\varrho(Z)\) for the leading
minor of order \(\varrho\). Set
\[
\Delta(Z)=|\det Z|^2-|D_\varrho(Z)|^2,\qquad
c_G=\frac{\vol U(k)}{\vol U(r)}\frac{2\pi^k}{(k-1)!}.
\]
For \(\Delta(Z)>0\) let \(h=e_n^{\mathsf t}Z^{-1}\), let
\(d_Z=(1-|h_n|^2)^{1/2}\), and put \(D_Z=\diag(1,\ldots,1,d_Z)\).
Complete the frame by \(F'=(e_1^*,\ldots,e_\varrho^*,x_0)\)
with \(x_0\) a fixed positive unit vector. In the basis \((F,F')\)
and with identity on its orthogonal complement, choose the section
\(\gamma_Z\) with matrix \(Y_Z X_Z^{-1}\), where
\[
\begin{gathered}
X_Z=\begin{pmatrix} Z^{-1}&B_{Z^*}D_Z^{-1}\\0&1\end{pmatrix},
\qquad
Y_Z=\begin{pmatrix} B_Z&(Z^*)^{-1}D_Z^{-1}\\D_Z&0\end{pmatrix},\\
B_Z=-\begin{pmatrix}h_{<n}^*h_{<n}/2&h_{<n}^*h_n\\0&1\end{pmatrix}.
\end{gathered}
\]
The first block column sends \(F\) to
\((FB_Z+F'D_Z)Z\). Substitution in the two forms gives the unitary
identity and \(Z(\gamma_Z)=Z\). The analogous next column of the
inverse is
\begin{equation}\label{eq:real-inverse-section}
\gamma_Z^{-1}F=(FB_{Z^*}+F'D_Z)Z^* .
\end{equation}
Witt extension applied to the two independent frames gives
\(g=a_L\gamma_{Z(g)}a_R^{-1}\) with \(a_L,a_R\in\mathsf U^0H_0\).
The independence follows from the block Gram matrix of \((F,gF)\):
its determinant is nonzero when \(\Delta(Z(g))>0\).

## Proof

*Transcribed verbatim: sections/real-cell.tex, lines 666-700 (running text of the manuscript).*

\subsubsection{The real frame matrix and its density}

Put \(Z(g)=F^*JgF\), and write \(D_\varrho(Z)\) for the leading
minor of order \(\varrho\). Set
\[
\Delta(Z)=|\det Z|^2-|D_\varrho(Z)|^2,\qquad
c_G=\frac{\vol U(k)}{\vol U(r)}\frac{2\pi^k}{(k-1)!}.
\]
For \(\Delta(Z)>0\) let \(h=e_n^{\mathsf t}Z^{-1}\), let
\(d_Z=(1-|h_n|^2)^{1/2}\), and put \(D_Z=\diag(1,\ldots,1,d_Z)\).
Complete the frame by \(F'=(e_1^*,\ldots,e_\varrho^*,x_0)\)
with \(x_0\) a fixed positive unit vector. In the basis \((F,F')\)
and with identity on its orthogonal complement, choose the section
\(\gamma_Z\) with matrix \(Y_Z X_Z^{-1}\), where
\[
\begin{gathered}
X_Z=\begin{pmatrix} Z^{-1}&B_{Z^*}D_Z^{-1}\\0&1\end{pmatrix},
\qquad
Y_Z=\begin{pmatrix} B_Z&(Z^*)^{-1}D_Z^{-1}\\D_Z&0\end{pmatrix},\\
B_Z=-\begin{pmatrix}h_{<n}^*h_{<n}/2&h_{<n}^*h_n\\0&1\end{pmatrix}.
\end{gathered}
\]
The first block column sends \(F\) to
\((FB_Z+F'D_Z)Z\). Substitution in the two forms gives the unitary
identity and \(Z(\gamma_Z)=Z\). The analogous next column of the
inverse is
\begin{equation}\label{eq:real-inverse-section}
\gamma_Z^{-1}F=(FB_{Z^*}+F'D_Z)Z^* .
\end{equation}
Witt extension applied to the two independent frames gives
\(g=a_L\gamma_{Z(g)}a_R^{-1}\) with \(a_L,a_R\in\mathsf U^0H_0\).
The independence follows from the block Gram matrix of \((F,gF)\):
its determinant is nonzero when \(\Delta(Z(g))>0\).
