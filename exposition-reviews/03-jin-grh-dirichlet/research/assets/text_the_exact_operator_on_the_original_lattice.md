---
type: proposition
title: "The exact operator on the original lattice"
status: draft
source:
  kind: "original"
  location: "sections/first-order-return.tex, lines 1042-1075 (running text of the manuscript)"
depends_on: ["text_the_local_operator_at_a_split_auxiliary_prime"]
uses_definitions: ["def_hermitian_spaces_x_j_y_j"]
tags: ["grh-manuscript", "sec-first-order-return"]
---

The assertions established in this passage of the running text (`sections/first-order-return.tex, lines 1042-1075 (running text of the manuscript)`, under the heading “The exact operator on the original lattice”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `subsec:fo-exact-return`.

## Proof

*Transcribed verbatim: sections/first-order-return.tex, lines 1042-1075 (running text of the manuscript).*

\subsection{The exact operator on the original lattice}
\label{subsec:fo-exact-return}

Let \(b\in\mathcal H\) be the normalizer and \(P_{\mathrm{supp}}\in\mathcal O[X]\)
the support polynomial with \(P_{\mathrm{supp}}(0)\ne0\). Write \(\mathcal X\)
for the cut and \(\pi\in\mathcal X\) for the selected system. We use
a polynomial \(f\in\mathcal H[X_j:j\in J]\) with these properties
\begin{equation}\label{eq:fo-coefficient-requirements}
\begin{aligned}
bf&\in\mathcal J_\nu=(m_\nu\tr U(g),\ R_j(g)-X_jS_j(g): j,g),\\
b|_{\mathcal X}&=0,\qquad (f_I)|_{\mathcal X}=0\quad(I\subsetneq J),\\
f_J(\pi)&=d_\pi,\qquad f_I=\left[\prod_{i\in I}X_i\right]f .
\end{aligned}
\end{equation}
The trace relations apply to \(bf\). The full square-free
coefficient of \(f\) is the one used on the original level.

For every system at which some integral Hecke element vanishes but
is a unit at \(\pi\), select one such element. Let \(A\) be their
product and put
\[
k=|J|+1,\qquad T=A P_{\mathrm{supp}}(b),\qquad P=c^2 T,\qquad s=A^k f_J .
\]
On original-level systems where \(T\ne0\), the coefficientwise
congruence used to obtain \eqref{eq:fo-root-string} holds. The difference of a
characteristic coefficient and its value at that system is an
integral Hecke element vanishing there. Its norm at \(\pi\) is
less than one by the defining property of \(A\), and \(A(\pi)\)
is a unit. The normalizer, the support polynomial, and the number
of indices \(J\) are fixed before the auxiliary primes are chosen
at modulus \(m_\nu\). We can therefore take \(m_\nu\) divisible
in \(\mathcal O\) by \(\kappa(c^2P_{\mathrm{supp}}(0))^k\). Write
\(w_0=m_\nu/(\kappa(c^2P_{\mathrm{supp}}(0))^k)\in\mathcal O\).
