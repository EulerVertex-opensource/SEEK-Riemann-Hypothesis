---
type: proposition
title: "The local loss bound"
status: draft
source:
  kind: "original"
  location: "sections/crystalline-defect.tex, lines 2433-2583 (running text of the manuscript)"
depends_on: ["existence_of_comparison_data", "text_crystalline_cocycles_on_the_row_lattices"]
uses_definitions: ["conv_ell_adic_normalization", "def_comparison_scales", "def_denominator_constants", "def_weights_and_harish_chandra_parameters"]
tags: ["grh-manuscript", "sec-crystalline-defect"]
---

The assertions established in this passage of the running text (`sections/crystalline-defect.tex, lines 2433-2583 (running text of the manuscript)`, under the heading “The local loss bound”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

We prove the local loss estimate using the period
estimates just stated. Put \(x_b=1\) on the row
and \(x_b=t_{\max}\) on a string block. Then
\begin{equation}\label{eq:crys-defect-one-place}
\operatorname{len}_\ell\bigl(Z_f(T_b^\dagger)/H_v(T_b^\dagger)\bigr)
\le D_v n_b\,\frac{L_\ell}{x_b}.
\end{equation}
Choose \(x\) large enough that
\begin{equation}\label{eq:crys-defect-size}
\begin{gathered}
99(Q_*^2+(W+1)Q_*+Q_*+W+m)\le h_2,\\
99h_2^3\le b_2,\qquad 99b_2(h_2^3+1)\le b_1,\\
2\log(4b_1)<m,\qquad
99((\eta+W)Q_*+\eta+h_2)\le h_2^3 .
\end{gathered}
\end{equation}
Indeed \(k\asymp r\asymp x^5\), \(h_2=r^8\),
\(m\asymp x^{1/2}\), \(b_1\sim b\),
and \(b_2\sim xb/x_1\) on the scales of
Section~\ref{sec:parameter-choice}. Thus
\(0\le\delta_j<\eta\), \(\delta_j+W\le b_2\), and
\(e_v\le D_v\le2f\le h_2\) as well.

## Proof

*Transcribed verbatim: sections/crystalline-defect.tex, lines 2433-2583 (running text of the manuscript).*

\subsection{The local loss bound}

We prove the local loss estimate using the period
estimates just stated. Put \(x_b=1\) on the row
and \(x_b=t_{\max}\) on a string block. Then
\begin{equation}\label{eq:crys-defect-one-place}
\operatorname{len}_\ell\bigl(Z_f(T_b^\dagger)/H_v(T_b^\dagger)\bigr)
\le D_v n_b\,\frac{L_\ell}{x_b}.
\end{equation}
Choose \(x\) large enough that
\begin{equation}\label{eq:crys-defect-size}
\begin{gathered}
99(Q_*^2+(W+1)Q_*+Q_*+W+m)\le h_2,\\
99h_2^3\le b_2,\qquad 99b_2(h_2^3+1)\le b_1,\\
2\log(4b_1)<m,\qquad
99((\eta+W)Q_*+\eta+h_2)\le h_2^3 .
\end{gathered}
\end{equation}
Indeed \(k\asymp r\asymp x^5\), \(h_2=r^8\),
\(m\asymp x^{1/2}\), \(b_1\sim b\),
and \(b_2\sim xb/x_1\) on the scales of
Section~\ref{sec:parameter-choice}. Thus
\(0\le\delta_j<\eta\), \(\delta_j+W\le b_2\), and
\(e_v\le D_v\le2f\le h_2\) as well.

\paragraph{The tame level primes.}
If \(\ell=g_i\), then \(F_v=\Q_\ell\),
so the sign and center are fixed at \(v\).
The finite label supplies a list of at most
\(r+t_{\max}\) inertial roots, each killed by
\(X^{\ell^i-1}-1\) for some \(1\le i\le r\).
This uses the prescribed list of roots of the
translated label with the string factor, including
the inverse-conjugate list at the opposite place.
A root in this list lies in the unramified extension
of degree \(i\), since its order is prime to \(\ell\)
and divides \(\ell^i-1\). Hence the product of its
monic minimal polynomials, over the list, gives a
common integral annihilator of degree at most
\(N_0'=(r+t_{\max})r\). The other common annihilator
is \(X^{E_0}-1\) as in the tame estimate.
The row and character blocks have these
annihilators by restriction from the selected
direct sum. In the Tate dual, the annihilator at
an inertial element is read using its inverse
on the original block.

The tame estimate applies with \(V_*=W\) and
\(\eta_*=\eta\), since the center is at most \(B_j\),
\(\ell\ge b^{10}\), and \(\kappa,\eta,W\)
are polynomial in \(x\). Its exponent
\(3\kappa+150(\eta+W+1)\) is likewise polynomial
in \(x\). Since \(v_\ell(g)\ge1\),
\[
2\bigl(3\kappa+150(\eta+W+1)\bigr)
\le 10^6\frac{m}{k t_{\max}}\,b_1 v_\ell(g)
\le \frac{L_\ell}{x_b}
\]
for large \(x\). Equation~\eqref{eq:crys-defect-power}
now gives \eqref{eq:crys-defect-one-place}.

\paragraph{The crystalline primes.}
Suppose \(\ell\nmid g\). Put
\[
\lambda=\lambda_\ell,\qquad X=\left\lfloor
\frac{2\lambda}{Q_*}\right\rfloor,
\qquad \mu=\left\lfloor\frac{n_bm}{kx_b}\right\rfloor .
\]
The factorial term in \(\lambda\) gives
\(2b_1<\ell(\lambda+1)\). Also
\(\lfloor\log_\ell(2B_j)\rfloor+1\le m\)
by \eqref{eq:crys-defect-size}.

If \(\ell\le Q_*\), take \(J=\lfloor\log_\ell
h_2^3\rfloor\) as above. Use \(\eta_*=2b_2\),
\(V_*=W\), and \(W_*=9b_2\). The inequalities
\(W_*\ge V_*+4\eta_*\) and \(G_j+W\le2b_2\)
follow from the size bounds. Since \(\lambda\ge Q_*\)
in this range, \(X\ge\lambda/Q_*\). Therefore
\[
2B_j\le4b_1<4Q_*\lambda\le4Q_*^2X\le h_2^2X .
\]
This gives \(2e_vB_j\le\ell^{J+1}X\), and
\(8e_v\le\ell^{J+1}\) follows from
\(8h_2<h_2^3<\ell^{J+1}\). Also
\(11(\ell^J+1)9b_2\le b_1\).
The sum \(J+1+d_v+\lfloor\log_\ell(2B_j)\rfloor\)
is at most \(h_2\), using \(e_v\le h_2\) and
\(m=o(h_2)\). From \(h_2^2X>2b_1\ge198b_2h_2^3\)
we obtain the remaining bound
\(4(J+1+d_v+\lfloor\log_\ell(2B_j)\rfloor)9b_2\le X\).
The sparse-thick bound gives an annihilating
power with exponent at most \(10^4 Xm\).

If \(\ell>Q_*\) and \(\lambda\ge h_2^3\), use the
two-size bound with \(V_*=W\), \(\eta_*=\eta\),
\(W_*=W+4\eta\). The chart is unramified.
By \eqref{eq:crys-defect-size}, \(5W_*\le G_j\)
and \(W_*\le X\).
Since \(\lambda\ge2Q_*\), one has
\(X\ge3\lambda/(2Q_*)\), and hence
\[
X\ell^2>\ell(\lambda+1)>2b_1\ge B_j,\qquad
X\ell\ge\frac{\ell(\lambda+1)}{2Q_*}>
\frac{b_1}{Q_*}>2G_j.
\]
The exponent is again at most \(10^4 Xm\).
In both cases \eqref{eq:crys-defect-power} bounds
the normalized length by \(2\cdot10^4D_v n_b Xm\).

Finally suppose \(\ell>Q_*\) and \(\lambda<h_2^3\).
Take \(A=2(\lambda+1)\) in the third estimate.
Then \(A\le2h_2^3\) and
\(\ell>2b_1/h_2^3\ge198b_2\).
For either center \(C\in\{B_j,G_j\}\),
\[
C+W+\eta\le2b_1
<2\ell(\lambda+1)-6(\lambda+1)=(\ell-3)A.
\]
For the middle inequality use
\(2\ell(\lambda+1)>4b_1\) and
\(6h_2^3<2b_1\).
The forbidden radius \(6(A+\eta+W)\) is at most
\(18h_2^3<C\). Around zero and the thin centers the
absolute values are smaller than \(\ell\).
Around a thick center a nonzero multiple of \(\ell\)
would have absolute value in
\((b_1-30h_2^3,b_1+30h_2^3]\), giving
\(\lambda\ge h_2^3\) by the product in the definition
of \(\lambda_\ell\). Thus the required gap holds.
The defect is zero on the string blocks by their
dual jump sets. It is also zero on the row when
\(\lambda<\lfloor h_2/5\rfloor\), since then
\(A<h_2/2\) and both sides avoid \([-A,0)\).
Otherwise \(W+1\le X\), by the first inequality in
\eqref{eq:crys-defect-size}, and \(A+1\le6\lambda\).
As \(D_v=f_v\) in the unramified case, the third
estimate bounds the normalized length by
\(11D_v(6\mu\lambda+n_b X)\).

In all three crystalline cases the normalized
length is at most
\[
10^5D_v(n_bXm+\mu\lambda)
\le 3\cdot10^5D_v\frac{n_bm}{kx_b}\lambda
\le D_v n_b\frac{L_\ell}{x_b}.
\]
Here the first summand uses \(X\le2\lambda/(kt_{\max})\)
and \(x_b\le t_{\max}\). This proves
\eqref{eq:crys-defect-one-place}.
