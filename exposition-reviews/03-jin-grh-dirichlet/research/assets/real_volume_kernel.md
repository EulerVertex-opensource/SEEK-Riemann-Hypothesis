---
type: lemma
title: "Majorant for the volume quotient"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 1129-1144 (\\label{lem:real-volume-kernel})"
depends_on: ["text_bessel_integrals_at_the_real_places_15"]
uses_definitions: ["def_finite_ideles_a_f_and_u_j"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "lem:real-volume-kernel"
---

\label{lem:real-volume-kernel}
Let \(\sigma(y)\le\theta\) with \(\theta\ge1\).
Fix the frame Gram matrix \(Z\) and a normal form of level \(j\)
as in Appendix~\ref{app:local}. Write \(z_0=Z_{\le j,\le j}\).
Let \(E_\sigma\colon \C^a\longrightarrow\C^j\) be a coordinate
inclusion, and \(D\in{\rm GL}_a(\C)\). Suppose the positive middle
block of the first \(j\) columns of \(\gamma F\) has the form
\(V_0 + A D E_\sigma^* z_0\) with \(A\in\C^{k\times a}\).
There is a nonnegative function \(K\) of \(A\) majorizing the
volume quotient for all such \(\gamma\), with
\begin{equation}\label{eq:real-volume-kernel}
\int K(A)\,dA\le
\left(\frac{(2\theta^2)^j}{|\det z_0|}\right)^{k+n}
\left(\frac{\pi^a}{a!\,\theta^{2a}|\det D|^2}\right)^k .
\end{equation}

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 1146-1194.*

Let \(F_j\) be the first \(j\) columns of \(F\), \(E_j\) its
coordinate inclusion, and \(B=((1-J)F)^*y^{-1}\) normalized on
the left so that \(BF=1\). Put
\[
t=\gamma F_j z_0^{-1},\quad P_0=Z_{*,\le j}z_0^{-1},
\quad T=\theta L_{\le j,\le j},\quad C=T P_0^* B,
\]
where \(L\) is the unitriangular frame matrix of \(\omega\)
with \(\|\omega y\|\le\theta\). The normal form gives triangular
column relations \(\gamma F Y_b=F X_b\) for \(b>j\), with both
diagonal coefficients of modulus one. Since \(P_0^*X_b=0\)
by orthogonality to \(\gamma F_j\), these relations, together
with the first \(j\) columns, show
\[
|\det(B\gamma F)|
=|\det(1+(Bt z_0-E_j)P_0^*)|
=|\det z_0|\,\theta^{-2j}|\det(CtT^*)|.
\]
The same calculation for \(j=n\) uses just the first \(j\)
columns. The case \(j=0\) has volume quotient one.

Set \(Y=JtT^*-C^*\). Then \(F^*Y=0\), so if \(Y_+\)
is its positive middle projection, \(Y^*JY=Y_+^*Y_+\).
Also \((Cy)(Cy)^*=-CJC^*\), since \((1-J)F\) is negative.
The matrix \(Q_0=\theta^{-1}(\omega y)^{-1}F_j\) is a
contraction and \((Cy)Q_0=1\). Thus
\(-CJC^*\succeq1\). Expanding \(Y^*JY\) and using \(t^*Jt\preceq0\)
gives
\(-CtT^*-(CtT^*)^*\succeq1+Y_+^*Y_+\).
The determinant of a complex matrix with positive Hermitian
part has modulus at least the determinant of that part:
conjugating by the positive square root reduces this to
\(|\det(1+S)|\ge1\) for \(S\) skew-Hermitian.
Hence \(|\det(CtT^*)|\ge2^{-j}\det(1+G_0^*G_0)\), where
\(G_0=Y_+E_\sigma=A D E_\sigma^*T^*E_\sigma+C_0\) and
\(C_0\) is fixed. The coefficient of \(A\) has determinant
of modulus \(|\det D|\theta^a\). This supplies the majorant.
For its integral, integrate the rows of \(G_0\) one at a time.
If the accumulated positive matrix is \(B_0\), the next
row changes its determinant by \(1+xB_0^{-1}x^*\).
Changing to \(xB_0^{-1/2}\) contributes the Jacobian
\(\det B_0\). The exponents of the one-row integrals are
\(k+n,k+n-1,\ldots,n+1\); all are at least \(a+1\).
Each integral of \((1+\|x\|^2)^{-a-1}\) on \(\C^a\)
equals \(\pi^a/a!\) by polar coordinates. The change of
matrix variable from \(A\) to \(G_0\) gives the determinant
factor of \eqref{eq:real-volume-kernel}.
