---
type: proposition
title: "Bessel integrals at the real places (part 5)"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 528-574 (running text of the manuscript)"
depends_on: []
uses_definitions: ["def_automorphic_data", "def_definite_weights"]
tags: ["grh-manuscript", "sec-real-cell"]
---

The assertions established in this passage of the running text (`sections/real-cell.tex, lines 528-574 (running text of the manuscript)`, under the heading “Bessel integrals at the real places (part 5)”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

For the class \(c\) let \(\mathsf U_c(g)\) be its rational principal
level subgroup, and let \(\mathsf U^0_c(g)\) be the subgroup fixing
the frame pointwise. There is a measurable
\(0\le\omega_c\le1\) on the real group, invariant under
\(\mathsf U^0H_0\) at infinity, with sum one over
\(\mathsf U^0_c(g)\backslash\mathsf U_c(g)\) and such that on
\(\sigma\le R_c\) its support belongs to \(\mathcal B_{R_B}\) at
every real place. To obtain it, use the normalized indicator of the
frame bounds
\begin{equation}\label{eq:real-frame-indicator}
\bigl\|y_v^{-1}u_v F_a\bigr\|
\le b^{60\varrho+92}\sigma(y_v)\qquad(v,\ a).
\end{equation}
Only the upper triangular frame matrix of \(u\) enters these
bounds. Its entries are discrete on rational cosets, and the bounds
enclose a compact set of such matrices for fixed \(y\). There is
always a qualifying matrix. To see this, choose a real unipotent
putting \(y\) in the norm box and reduce the strict upper
triangular entries of its frame matrix by rational elementary
unipotents, successively from the lower rows upwards. In the
\((a,d)\)-entry the principal-level elementary transformation
adds a conjugate of an element in the ideal \(gN\OO_E\) with real
scale \(\lambda_{v,d}/\lambda_{v,a}\). The trace-dual basis gives
a representative with real absolute values at most
\(b^{60\varrho+91}\), by the bound on \(\varpi\), the inequalities
\(g\le b^{23}\), \(N\le b^{60n}\), and the frame scales.
A right elementary step in row \(a\) affects only the rows at or
above \(a\), and affects no other entry of that row, so the
reduction proceeds without changing a reduced entry. The sum over
at most \(n\) triangular entries in each column yields
\eqref{eq:real-frame-indicator}. Since \(n\) satisfies the standing
rank bound, \(b^{60\varrho+92}R_c\le R_B\). Invariance follows since
left multiplication by \(\mathsf U^0H_0\) fixes the
frame columns and \(\sigma\).
Combine \(\omega_c\) with a measurable cutoff for the discrete
group \(\mathsf U^0_c(g)\) to obtain the cutoff \(\beta_c\) of
\(\mathsf U_c(g)\). Both cutoffs take values in \([0,1]\). For a
product \(\prod_v a_v\) of left unipotent-invariant functions,
unfolding gives
\begin{equation}\label{eq:real-class-unfold}
\int \beta_c(y)\prod_v a_v(y_v)\,dy
=\nu\prod_v\int a_v\,d\dot y_v .
\end{equation}

## Proof

*Transcribed verbatim: sections/real-cell.tex, lines 528-574 (running text of the manuscript).*

\subsubsection{Class cutoffs and absolute convergence}

For the class \(c\) let \(\mathsf U_c(g)\) be its rational principal
level subgroup, and let \(\mathsf U^0_c(g)\) be the subgroup fixing
the frame pointwise. There is a measurable
\(0\le\omega_c\le1\) on the real group, invariant under
\(\mathsf U^0H_0\) at infinity, with sum one over
\(\mathsf U^0_c(g)\backslash\mathsf U_c(g)\) and such that on
\(\sigma\le R_c\) its support belongs to \(\mathcal B_{R_B}\) at
every real place. To obtain it, use the normalized indicator of the
frame bounds
\begin{equation}\label{eq:real-frame-indicator}
\bigl\|y_v^{-1}u_v F_a\bigr\|
\le b^{60\varrho+92}\sigma(y_v)\qquad(v,\ a).
\end{equation}
Only the upper triangular frame matrix of \(u\) enters these
bounds. Its entries are discrete on rational cosets, and the bounds
enclose a compact set of such matrices for fixed \(y\). There is
always a qualifying matrix. To see this, choose a real unipotent
putting \(y\) in the norm box and reduce the strict upper
triangular entries of its frame matrix by rational elementary
unipotents, successively from the lower rows upwards. In the
\((a,d)\)-entry the principal-level elementary transformation
adds a conjugate of an element in the ideal \(gN\OO_E\) with real
scale \(\lambda_{v,d}/\lambda_{v,a}\). The trace-dual basis gives
a representative with real absolute values at most
\(b^{60\varrho+91}\), by the bound on \(\varpi\), the inequalities
\(g\le b^{23}\), \(N\le b^{60n}\), and the frame scales.
A right elementary step in row \(a\) affects only the rows at or
above \(a\), and affects no other entry of that row, so the
reduction proceeds without changing a reduced entry. The sum over
at most \(n\) triangular entries in each column yields
\eqref{eq:real-frame-indicator}. Since \(n\) satisfies the standing
rank bound, \(b^{60\varrho+92}R_c\le R_B\). Invariance follows since
left multiplication by \(\mathsf U^0H_0\) fixes the
frame columns and \(\sigma\).
Combine \(\omega_c\) with a measurable cutoff for the discrete
group \(\mathsf U^0_c(g)\) to obtain the cutoff \(\beta_c\) of
\(\mathsf U_c(g)\). Both cutoffs take values in \([0,1]\). For a
product \(\prod_v a_v\) of left unipotent-invariant functions,
unfolding gives
\begin{equation}\label{eq:real-class-unfold}
\int \beta_c(y)\prod_v a_v(y_v)\,dy
=\nu\prod_v\int a_v\,d\dot y_v .
\end{equation}
