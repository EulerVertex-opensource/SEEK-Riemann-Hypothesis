---
type: proposition
title: "The bottom term for the marked vectors"
status: draft
source:
  kind: "original"
  location: "sections/finite-cell.tex, lines 492-600 (running text of the manuscript)"
depends_on: ["text_archimedean_trace_matching", "text_finite_measures_for_the_open_cell", "text_local_comparisons", "text_the_finite_fourier_estimates"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups", "def_residue_characters_and_lift_characters"]
tags: ["grh-manuscript", "sec-finite-cell"]
---

The assertions established in this passage of the running text (`sections/finite-cell.tex, lines 492-600 (running text of the manuscript)`, under the heading “The bottom term for the marked vectors”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

The conjugacy average is \(m_g k_0^1(1,x)\) by
\eqref{eq:finite-cell-phase-pair} and Haar disintegration.
The cap just proved, with Cauchy--Schwarz at the
first capped floor, gives
\(1_{G\setminus K_1}|k_0^1(1,x)|^4\le
e_0^{2s_0}\mathcal D_0(x)\).
Use \eqref{eq:finite-cell-shell} at depth \(1\), where
\(L_\alpha=2\), with exponent \(t+1+n+10^9n^4\).
When \(k\ge t+10^{10}n^4\) this yields
\[
\int_{G\setminus K_1}|k_0^1(1,x)|^2\,dM(x)
\le R_Z e_0^{t+1+n+10^9n^4}2^{10^9n^4}
\le R_Z v_0^{t+1}2^{-n}.
\]
Combining with the exact integral on \(K_1\) gives
\begin{equation}\label{eq:finite-cell-conjugacy}
\mathcal K(Z)\le M(Z)M(K_1)
\bigl(M(Z)+2^{-n}v_0^{t+1}\bigr).
\end{equation}

For each pair of places \(w,\bar w\) with \(w\in\Sigma\)
take the subgroup of \(K\) fixing the given nonzero
residue vector in the prescribed action. At \(\bar w\)
this is the inverse adjoint action. At the other places
take all of \(K\), and call the resulting product \(Z\).
It contains the projection of every residue element in
\(\Omega_\Sigma\). At a marked pair above \(g_i\), the reduction
\(\mathrm{GL}_r(\F_{g_i})\) acts transitively on nonzero vectors,
so \(M(Z)/M(K)=(g_i^r-1)^{-1}\) on that factor.
Also \(v_0\le 2/g_i\le b^{-9}\) there,
and \eqref{eq:finite-cell-haar} gives \(M(K)\ge2^{-n}\).
Using \(t=k-10^{10}n^4\), the two contributions in
\eqref{eq:finite-cell-conjugacy}, divided by \(M(K)\),
are each at most \(\tfrac12 b^{-6k}\), by
\(g_i\ge b^{10}\), \(r>k\), and the standing lower
bound for \(k/n^9\).
The lower bound \(\mathcal K(K)\ge M(K)^2M(K_1)\) follows
from the integral on \(K_1\). The inequality on the
marked pair is therefore
\[
\frac{\mathcal K(Z)}{M(Z)}
\le b^{-6k}\frac{\mathcal K(K)}{M(K)} .
\]
The product over the place pairs has the same inequality
with \(b^{-6k|\Sigma|}\), since the character and the Haar
integrations factor. Any common scalar of the Haar measure
at a pair cancels from this comparison.
For the full finite \(K\), use \(t=0\) in
\eqref{eq:finite-cell-conjugacy} and
\eqref{eq:finite-cell-haar}. Since \(2^{1-n}\le b^{-6}\),
the normalized bottom term satisfies
\begin{equation}\label{eq:finite-cell-bottom}
\frac{\mathcal I_0(1)}{R_Z}
=\frac{\mathcal K(Z)}{M(Z)M(K_1)}
\le (1+b^{-6})b^{-6k|\Sigma|}.
\end{equation}
The same conjugacy estimate with \(Z=K\), at just the
marked place pairs, is the bound used for the conjugacy
average in Appendix~\ref{app:local}.

## Proof

*Transcribed verbatim: sections/finite-cell.tex, lines 492-600 (running text of the manuscript).*

\subsection{The bottom term for the marked vectors}
\label{sec:finite-cell-bottom}

In the measure \(M\) above let
\[
\mathcal K(Z)=\int\left|\int_Z\chi_g(yxy^{-1})\,dM(y)\right|^2
dM(x),
\qquad v_0=\vol(R\setminus R^\times).
\]
The integral over \(x\in K_1\) is exactly
\(M(Z)^2M(K_1)\), by normality and the value of
\(\chi_g\) on \(K_1\). For \(x\notin K_1\) we claim
that each nonzero untwisted kernel pair meets a
floor whose ideal has volume at most
\(e_0=\min(v_0,1/2)\).

To prove the claim, take \(u,v\in\mathsf U\)
such that \(A=uy\), \(B=vyx\) lie in \(K\) and
\(A\equiv B\pmod g\), using a common nonzero
coordinate in \(W_Z\).
The \(a\)-th floor values lie in \(R\) since
multiplication by \(u\) preserves the earlier dual
zeros and the \(a\)-th coordinate, and carries the
close-pair vectors into \(R^r\). If the ideal
contains no unit then it is contained in
\(R\setminus R^\times\) and has index at least two.
If all floor ideals contain units, normalize a vector
from each to have the required dual entry one.
After multiplication by \(u\) these vectors give an
integral triangular dual frame \(w_a\) with
\[
(V-1)w_a\in gR^r,
\qquad V=vu^{-1}.
\]
This is the close-pair congruence and \(A\equiv B\pmod g\).
The vectors \(Vw_a\) are another integral triangular
dual frame, on which \((V^{-1}-1)Vw_a\) lies in \(gR^r\).
The middle and last block rows of \(V-1\) and
\(V^{-1}-1\) vanish on the nondual columns. Back
substitution through the two triangular frames
makes these rows divisible by \(g\).
The adjoint identity
\(V^{-1}-1=J^{-1}(V-1)^*J\), for the unimodular
Gram matrix \(J\), recovers the remaining nondual
columns. A last substitution in the first frame
makes the remaining dual columns divisible as well.
It follows that \(V\in K_1\), and then that
\(x=A^{-1}V^{-1}B\in K_1\). This proves the claim.

The conjugacy average is \(m_g k_0^1(1,x)\) by
\eqref{eq:finite-cell-phase-pair} and Haar disintegration.
The cap just proved, with Cauchy--Schwarz at the
first capped floor, gives
\(1_{G\setminus K_1}|k_0^1(1,x)|^4\le
e_0^{2s_0}\mathcal D_0(x)\).
Use \eqref{eq:finite-cell-shell} at depth \(1\), where
\(L_\alpha=2\), with exponent \(t+1+n+10^9n^4\).
When \(k\ge t+10^{10}n^4\) this yields
\[
\int_{G\setminus K_1}|k_0^1(1,x)|^2\,dM(x)
\le R_Z e_0^{t+1+n+10^9n^4}2^{10^9n^4}
\le R_Z v_0^{t+1}2^{-n}.
\]
Combining with the exact integral on \(K_1\) gives
\begin{equation}\label{eq:finite-cell-conjugacy}
\mathcal K(Z)\le M(Z)M(K_1)
\bigl(M(Z)+2^{-n}v_0^{t+1}\bigr).
\end{equation}

For each pair of places \(w,\bar w\) with \(w\in\Sigma\)
take the subgroup of \(K\) fixing the given nonzero
residue vector in the prescribed action. At \(\bar w\)
this is the inverse adjoint action. At the other places
take all of \(K\), and call the resulting product \(Z\).
It contains the projection of every residue element in
\(\Omega_\Sigma\). At a marked pair above \(g_i\), the reduction
\(\mathrm{GL}_r(\F_{g_i})\) acts transitively on nonzero vectors,
so \(M(Z)/M(K)=(g_i^r-1)^{-1}\) on that factor.
Also \(v_0\le 2/g_i\le b^{-9}\) there,
and \eqref{eq:finite-cell-haar} gives \(M(K)\ge2^{-n}\).
Using \(t=k-10^{10}n^4\), the two contributions in
\eqref{eq:finite-cell-conjugacy}, divided by \(M(K)\),
are each at most \(\tfrac12 b^{-6k}\), by
\(g_i\ge b^{10}\), \(r>k\), and the standing lower
bound for \(k/n^9\).
The lower bound \(\mathcal K(K)\ge M(K)^2M(K_1)\) follows
from the integral on \(K_1\). The inequality on the
marked pair is therefore
\[
\frac{\mathcal K(Z)}{M(Z)}
\le b^{-6k}\frac{\mathcal K(K)}{M(K)} .
\]
The product over the place pairs has the same inequality
with \(b^{-6k|\Sigma|}\), since the character and the Haar
integrations factor. Any common scalar of the Haar measure
at a pair cancels from this comparison.
For the full finite \(K\), use \(t=0\) in
\eqref{eq:finite-cell-conjugacy} and
\eqref{eq:finite-cell-haar}. Since \(2^{1-n}\le b^{-6}\),
the normalized bottom term satisfies
\begin{equation}\label{eq:finite-cell-bottom}
\frac{\mathcal I_0(1)}{R_Z}
=\frac{\mathcal K(Z)}{M(Z)M(K_1)}
\le (1+b^{-6})b^{-6k|\Sigma|}.
\end{equation}
The same conjugacy estimate with \(Z=K\), at just the
marked place pairs, is the bound used for the conjugacy
average in Appendix~\ref{app:local}.
