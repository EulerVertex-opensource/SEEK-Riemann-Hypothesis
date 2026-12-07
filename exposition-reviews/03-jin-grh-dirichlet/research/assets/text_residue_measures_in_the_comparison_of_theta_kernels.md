---
type: proposition
title: "Residue measures in the comparison of theta kernels"
status: draft
source:
  kind: "original"
  location: "sections/comparison-exchange.tex, lines 1-46 (running text of the manuscript)"
depends_on: ["text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_the_lifts_at_finite_level", "text_weights_and_measures"]
uses_definitions: []
tags: ["grh-manuscript", "sec-comparison-exchange"]
---

The assertions established in this passage of the running text (`sections/comparison-exchange.tex, lines 1-46 (running text of the manuscript)`, under the heading “Residue measures in the comparison of theta kernels”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

We use the lattice-stabilizer measure and the real measure of
Section~\ref{sec:hermitian-spaces}. For a definite group \(U\) with full
finite lattice stabilizer \(K_0\), write
\[
\Sigma_K f=\sum_{c\in U(E^+)\backslash U(\A_f)/K}
\frac{f(c)}{|\operatorname{Aut}_K(c)|},
\qquad K\subset K_0.
\]
The argument of \(f\) in this notation must be invariant at infinity
and on the right by \(K\). If a character occurs in a kernel, it is the
product with the vector of opposite character that enters \(\Sigma_K\).
For any such \(f\) and \(K\subset K'\subset K_0\),
\begin{equation}\label{eq:exchange-class-level}
\Sigma_K f
= \frac{1}{\vol K}\int_{[U]}f
= \Sigma_{K'}\Bigl(\sum_{k\in K'/K}f(\,\cdot\, k)\Bigr).
\end{equation}
In fact the integral of the sum on the right is \([K':K]\) times
the integral of \(f\). Thus this passage uses a sum, with no further
division by \([K':K]\).

For a finite set \(S\) containing one place from each of a set of
split pairs and a character \(\nu\) of the norm-one torus, set
\begin{equation}\label{eq:exchange-normalized-values}
\Pi_S(\nu,d)=
\left(\prod_{w\in S}Nw\right)^{d^2}
\prod_{a=1}^{d}|L^S(a,\nu)|^2\qquad(d\ge0).
\end{equation}
The \(L\)-function is that of \(z\mapsto\nu(z/\bar z)\) on the
ideles of \(E\), with the factors at \(S\cup\bar S\) omitted.
In particular \(\Pi_S(\nu,0)=1\). For the use of a negative index
in a constant term we put \(\Pi_S(\nu,-d)=\Pi_S(\nu,d)^{-1}\).
If the angular weight of \(\nu\) is positive at every real
place, these products are nonzero. Absolute convergence applies
at integers greater than one. At one, the square of the
base-changed character is nontrivial and the usual Hecke
nonvanishing on the \(1\)-line applies. Equivalently, for real
\(s>1\) the Euler products and
\(3+4\cos\theta+\cos(2\theta)\ge0\) give
\(\zeta_E^S(s)^3|L^S(s,\nu)|^4|L^S(s,\nu^2)|\ge1\).
A zero at one contradicts the simple pole of \(\zeta_E^S\) and
the holomorphy there of the two nontrivial Hecke \(L\)-functions.

## Proof

*Transcribed verbatim: sections/comparison-exchange.tex, lines 1-46 (running text of the manuscript).*

\subsection{Residue measures in the comparison of theta kernels}
\label{sec:comparison-exchange}

We use the lattice-stabilizer measure and the real measure of
Section~\ref{sec:hermitian-spaces}. For a definite group \(U\) with full
finite lattice stabilizer \(K_0\), write
\[
\Sigma_K f=\sum_{c\in U(E^+)\backslash U(\A_f)/K}
\frac{f(c)}{|\operatorname{Aut}_K(c)|},
\qquad K\subset K_0.
\]
The argument of \(f\) in this notation must be invariant at infinity
and on the right by \(K\). If a character occurs in a kernel, it is the
product with the vector of opposite character that enters \(\Sigma_K\).
For any such \(f\) and \(K\subset K'\subset K_0\),
\begin{equation}\label{eq:exchange-class-level}
\Sigma_K f
= \frac{1}{\vol K}\int_{[U]}f
= \Sigma_{K'}\Bigl(\sum_{k\in K'/K}f(\,\cdot\, k)\Bigr).
\end{equation}
In fact the integral of the sum on the right is \([K':K]\) times
the integral of \(f\). Thus this passage uses a sum, with no further
division by \([K':K]\).

For a finite set \(S\) containing one place from each of a set of
split pairs and a character \(\nu\) of the norm-one torus, set
\begin{equation}\label{eq:exchange-normalized-values}
\Pi_S(\nu,d)=
\left(\prod_{w\in S}Nw\right)^{d^2}
\prod_{a=1}^{d}|L^S(a,\nu)|^2\qquad(d\ge0).
\end{equation}
The \(L\)-function is that of \(z\mapsto\nu(z/\bar z)\) on the
ideles of \(E\), with the factors at \(S\cup\bar S\) omitted.
In particular \(\Pi_S(\nu,0)=1\). For the use of a negative index
in a constant term we put \(\Pi_S(\nu,-d)=\Pi_S(\nu,d)^{-1}\).
If the angular weight of \(\nu\) is positive at every real
place, these products are nonzero. Absolute convergence applies
at integers greater than one. At one, the square of the
base-changed character is nontrivial and the usual Hecke
nonvanishing on the \(1\)-line applies. Equivalently, for real
\(s>1\) the Euler products and
\(3+4\cos\theta+\cos(2\theta)\ge0\) give
\(\zeta_E^S(s)^3|L^S(s,\nu)|^4|L^S(s,\nu^2)|\ge1\).
A zero at one contradicts the simple pole of \(\zeta_E^S\) and
the holomorphy there of the two nontrivial Hecke \(L\)-functions.
