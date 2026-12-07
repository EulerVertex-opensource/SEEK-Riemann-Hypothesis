---
type: lemma
title: "Cut of the real Bessel vector"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 448-471 (\\label{lem:real-cutoff})"
depends_on: ["text_bessel_integrals_at_the_real_places", "text_bessel_integrals_at_the_real_places_3"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "lem:real-cutoff"
---

\label{lem:real-cutoff}
Let \(I\) be the coordinate set of \(Y\). Under
\eqref{eq:real-peak-input}--\eqref{eq:real-decay-input}, and with the
coefficient parameter bounded in absolute value by \(L\), assume
\(b\ge2000\) and \(r+L+1\le b^4\). The coordinates of
\(W=|I|^{1/2}Y/\|Y\|_{L^2(d\dot y)}\) are orthonormal,
and its cut \(V=\min(1,(R_c-\sigma)_+)W\) satisfies
\[
\|W\|_2^2=|I|,\quad
\|V\|_2^2\le |I|,\quad
\|W-V\|_2^2\le |I|b^{-10r^2}.
\]
There exist a left \(\mathsf U\)-invariant majorant \(A\) and a
finite measure \(\mu_0\) on \(G\) such that
\begin{equation}\label{eq:real-majorant}
\begin{gathered}
\max(\|W(y)\|,\|V(y)\|)\le A(y)
\le \mu_0\{t:\sigma(yt)\le R_c\},\\
\mu_0(G)\int A\,d\dot y\le b^{2r^3}|I|.
\end{gathered}
\end{equation}
On the set \(W\ne V\) the first inequality improves to
\(\max(\|W\|,\|V\|)\le b^{-3r^3 f}A\).

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 473-527.*

Put \(\omega_j(g)=(2/\|g\|)^j\),
\(B=\{g:\|g-1\|\le1\}\), \(C=16^M\), and
\[
\Phi(y)=\int_{\mathsf U H_0}\omega_{2M}(x^{-1}sy)\,ds,\qquad
d\mu(g)=\frac{C b^\eta\|Y(x)\|}{\vol B}\omega_M(g)\,dg.
\]
For \(t=x^{-1}sy\), a point with \(tg\in B\) satisfies
\(\sigma(yg)\le\sigma(x)\|tg\|\le R_c\) and
\(\omega_M(g)\ge C^{-1}\omega_M(t)\).
Thus \(\mu\{\sigma(yg)\le R_c\}\ge b^\eta\|Y(x)\|\omega_M(t)\).
Multiply by \(\omega_M(t)\), integrate over \(s\), and use the
second inequality in \eqref{eq:real-peak-input}. This gives
\(\Phi(y)\le\mu\{g:\sigma(yg)\le R_c\}\).
For the remaining estimates write \(I_0=\int_G\omega_{2M}(g)\,dg\).
Haar unfolding gives \(\int\Phi\,d\dot y=I_0\) because
\(dh\) has mass one. Set \(D_0=r+L+1\) and
\(\epsilon=(200D_0^5)^{-1}\). For \(\|g-1\|\le\epsilon\)
the small-ball estimate in the proof of
\eqref{eq:real-peak-laplace} gives \(|\psi_0(g)|\ge1/2\).
Schur orthogonality shows that this ball has measure
at most \(4/d\). Cover the norm ball \(\|g\|\le u\),
\(u\ge1\), by right translates of the small ball. A maximal
set with separation \(\epsilon/u\) has cardinality at most
\((1+2u^2/\epsilon)^{2r^2}\), and \(\|g^{-1}\|=\|g\|\)
ensures the covering. With radius one instead of \(\epsilon\)
the same argument uses translates of \(B\). Integrating the
two volume bounds in layers gives
\begin{equation}\label{eq:real-volume-inputs}
\int_G\omega_M(g)\,dg\le C\vol B,\qquad
dI_0\le8\bigl(2000(r+L+1)^6\bigr)^{2r^2}2^{2M}.
\end{equation}
Consequently \(\mu(G)\le C^2 b^\eta\|Y(x)\|\). Reproduction at
\(x\), followed by Cauchy--Schwarz and unfolding, gives
\[
\|Y(x)\|^2
\le d^2 I_0\int_{\mathsf U\backslash G}
\|Y(y)\|^2\Phi(y)\,d\dot y
\le d^2 I_0\mu(G)\|Y\|_2^2 .
\]
The first estimate in \eqref{eq:real-peak-input} and the case
\(j=0\) of \eqref{eq:real-decay-input} give \(\|Y\|\le\Phi\), hence
\(Y\in L^1\cap L^2\). The integral of \(YY^*\) commutes with
the irreducible compact type by left \(H_0\)-invariance of
\(d\dot y\). Its trace is \(\|Y\|_2^2>0\), since \(Y\) is
continuous and \(Y(x)\ne0\). Scaling gives the
claimed orthonormality. If \(W\ne V\), then \(\|x^{-1}sy\|>2b\) for
all \(s\), since otherwise \(\sigma(y)+1\le R_c\).
The case \(j=3r^3 f\) then yields the improved majorant.
Take \(A=a\Phi\) and \(\mu_0=a\mu\) with
\(a=|I|^{1/2}/\|Y\|_2\). The product in \eqref{eq:real-majorant} is
at most \(|I|(dI_0 C^2b^\eta)^2\le |I|b^{2r^3}\).
Finally \(\int A^2\le\mu_0(G)\int A\), so the squared error is
at most \(|I|b^{2r^3-6r^3 f}\le |I|b^{-10r^2}\).
