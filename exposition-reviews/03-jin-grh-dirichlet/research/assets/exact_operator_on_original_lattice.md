---
type: proposition
title: "The exact operator on the original lattice"
status: draft
source:
  kind: "original"
  location: "sections/first-order-return.tex, lines 1076-1087 (\\label{prop:fo-lattice-return})"
depends_on: ["local_operator_at_auxiliary_prime", "text_first_order_return_to_the_original_level", "text_the_exact_operator_on_the_original_lattice"]
uses_definitions: ["conv_ell_adic_normalization", "def_auxiliary_pairs_and_cuts"]
tags: ["grh-manuscript", "sec-first-order-return"]
manuscript_label: "prop:fo-lattice-return"
---

\label{prop:fo-lattice-return}
Let \(l,y\) be original-level forms. Assume \(y\) is supported
on \(\mathcal X\), and \(l,y\) have equal components on the
systems where \(P_{\mathrm{supp}}(b)\ne0\). There is an integral endomorphism
\(V'\in\mathcal R\) for which
\begin{equation}\label{eq:fo-exact-identity}
V'l = c\,s y .
\end{equation}
Thus if \(d l\) is integral for some positive integer \(d\),
then \(d c\,s y\) is integral on the original level. Also
\(v_\ell(s(\pi))=v_\ell(d_\pi)\).

## Proof

*Transcribed from the proof environment, sections/first-order-return.tex lines 1089-1148.*

In the module \(\mathcal R l/m_\nu\mathcal R l\) put
\(z=[\Psi_\Delta l]\), so \(N_Jz=[cl]\) by
\eqref{eq:fo-higman} and invariance of \(l\). For any \(D\in\mathcal H\)
divisible by \(T\) one has \(Dl=Dy\). Consequently
\begin{equation}\label{eq:fo-cyclic-test}
D N_Jz=0\quad\Longleftrightarrow\quad
c D y=m_\nu V l\text{ for some }V\in\mathcal R .
\end{equation}
This is an equivalence in the cyclic module, with the right side
an equality of forms in characteristic zero.

For \(I\subseteq J\) let
\(\Theta_I=\prod_{j\notin I}F_j\prod_{j\in I}N_j\), and assign the
zero operator to nonsquarefree monomials. For all \(u\) in the
module we claim
\begin{equation}\label{eq:fo-kernel-induction}
N_JT u=0,\qquad a+|I|>|J|\quad\Longrightarrow\quad
P^a\Theta_I u=0 .
\end{equation}
The case \(a=0\) has no such square-free \(I\). For the induction
let \(W=cP^{a-1}\Theta_I\). If \(j\in I\), right multiplication
by a residue operator at \(j\) leaves \(W\) fixed. If \(j\notin I\),
the difference under such multiplication is
\(P^{a-1}\Theta_{I\cup\{j\}}Z_{j,u'}\) for \(u'\in\Delta_j\),
by \eqref{eq:fo-local-tie}. Its action is zero by induction, as
\(N_JT Z_{j,u'}=0\). Thus \(W\) is invariant under right multiplication
by \(\Delta\). Multiplying \eqref{eq:fo-higman} on the left by \(W\)
yields \(cW=W\Psi_\Delta N_J\) on the module. Apply this equality
to \(Tu\) to get \eqref{eq:fo-kernel-induction}.

The substitution \(\mathcal L(f)=\sum_I\Theta_I f_I\) is additive.
Multiplication of a trace generator by any monomial is annihilated
by \(\kappa\mathcal L\) on the module. The trace generators divisible
by \(m_\nu\) vanish by the definition of the module. For a tie
generator, the degree-zero substitution at its prime cancels by
\eqref{eq:fo-local-tie}. At degree one use \(N_j R_j(g)=0\) and
the zero substitution at degree two.
Higher degrees have zero substitution throughout. Since Hecke
coefficients commute with every \(\Theta_I\), this proves
\(\kappa\mathcal L(bf)=0\). Expand \(P^k\) as
\[
P^k=(c^2P_{\mathrm{supp}}(0))^k A^k+b B\qquad (B\in\mathcal H).
\]
Here \(w_0\kappa(c^2P_{\mathrm{supp}}(0))^k=m_\nu\) annihilates the module, so
\(w_0\kappa P^k\mathcal L(f)=0\).

Apply this equality to \(z\). If \(I\subsetneq J\), then \(f_I y=0\)
and \eqref{eq:fo-cyclic-test} with \(D=T f_I\) gives
\(N_J T f_I z=0\). Equation \eqref{eq:fo-kernel-induction} kills this
term. Since \(\Theta_J=N_J\), the only remaining equation is
\(w_0\kappa P^k f_J N_J z=0\). Its Hecke factor is divisible by \(T\).
Use \eqref{eq:fo-cyclic-test} again to get
\(m_\nu V'l=cw_0\kappa P^k f_J y\). Because \(by=0\), the right side
is \(m_\nu c A^k f_J y\). Cancelling \(m_\nu\) proves
\eqref{eq:fo-exact-identity}. The left side remains an original-level
form by equality with the right side there, and integrality is the
class-value condition on that same form. Finally \(A(\pi)\) is a unit
and \(f_J(\pi)=d_\pi\), which proves the valuation assertion.
