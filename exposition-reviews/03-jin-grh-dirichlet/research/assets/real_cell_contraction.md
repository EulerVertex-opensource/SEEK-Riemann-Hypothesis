---
type: lemma
title: "Contraction estimate on the real cell"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 795-814 (\\label{lem:real-cell-contraction})"
depends_on: ["real_cell_haar_measure", "text_bessel_integrals_at_the_real_places_11", "text_bessel_integrals_at_the_real_places_9"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "lem:real-cell-contraction"
---

\label{lem:real-cell-contraction}
Let \(R\ge b\), let \(\Delta=\Delta(Z(\gamma))>0\), and suppose
\(y,\gamma^{-1}y\in\mathcal B_R\) for some \(y\).
There exist a compact set \(A_\gamma\), a probability law for
\(t\in\mathsf U^0H_0\), and a finite measure \(m_\gamma\)
supported on \(A_\gamma\) such that for every bounded measurable
scalar \(a\)
\begin{equation}\label{eq:real-cell-mass}
\begin{aligned}
{\bf E}_t
\left\|\int_{A_\gamma}a(y)W(\gamma t y)\otimes W(t y)^*\,dy
\right\|^2&\le\int |a|^2\,dm_\gamma,\\
m_\gamma(G)&\le
\left(\frac{R^{9n}}{\Delta}\right)^{10^5n^4}
\frac{|I|^2}{d\,c_G(\Delta/2)^{k-1}} .
\end{aligned}
\end{equation}
Almost surely, \(y\in\mathcal B_R\) with \(\sigma(\gamma t y)\le R\)
implies \(y\in A_\gamma\).

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 816-1001.*

Write \(M_1=R^{9n}/\Delta\), \(Q=M_1^{9n}\),
\(T=Q^5\), \(P=T^n\). From the two bounded frames,
\(|Z_{ab}|\le R^2\); Hadamard gives \(\Delta\le R^{6n}\).
In particular \(M_1\ge R\). On the \(P^{-6}\)-neighborhood
of \(Z=Z(\gamma)\) the determinant formula and the adjugate
give \(\Delta(Z')\ge\Delta/2\) and
\(\max(\|Z'\|,\|(Z')^{-1}\|,d_{Z'}^{-1})\le P\).
For instance, the derivative of each last or next-to-last
minor with respect to one entry is bounded by
\(n!(2M_1^2)^{n-1}\) throughout the neighborhood.
The formulas for \(Y_{Z'},X_{Z'}^{-1}\) then give
\(\|\gamma_{Z'}\|\le P^{12}\) and
\(\|\partial\gamma_{Z'}\|\le4P^{18}\) in each real coordinate.

Write \(\gamma=a_L\gamma_Za_R^{-1}\).
We use a compact tube \(A_\gamma=\Omega\{\|z\|\le T\}\) where
\(\Omega\subset\mathsf U^0\) has positive finite measure, with
\[
\|y\|\le P^{20}\ (y\in A_\gamma),\qquad
\int_{\mathsf U^0}{\bf1}_{A_\gamma}(uy)\,du\le T|\Omega|.
\]
In the isotropic, middle and opposite blocks of the Witt
frame, \(u-1\) for \(u\in\mathsf U^0\) has entries only in
the strictly upper blocks. Let \(d_0\) act by \(T^6,1,T^{-6}\)
on those three blocks, respectively. This is an isometry.
When \(\varrho=0\) take \(d_0=1\). Conjugation by \(d_0^{-1}\)
contracts each of the upper blocks by a factor at most \(T^{-6}\).
In particular \(\|d_0\|,\|d_0^{-1}\|\le T^{6\varrho}\) and
\(\|d_0^{-1}ud_0-1\|\le r^2\|u\|/T^6\).
Set \(\Omega_i=\{u:\|d_0^{-1}ud_0\|\le i+2\}\).

To compare the Haar volumes, put
\(\mathcal U=d_0^{-1}\mathsf U^0d_0\) and \(R_0=10r^2+2\).
Choose a maximal \(R_0^{-1}\)-separated set in
\(\{h\in\mathcal U:\|h\|\le R_0\}\). The disjoint
ambient matrix balls of radius \((2R_0)^{-1}\) about the
centers lie in the ball of radius \(R_0+(2R_0)^{-1}\).
There are at most \((1+2R_0^2)^{2r^2}\) centers.
If \(h_c\) is a center within \(R_0^{-1}\) of \(h\), then
\(h_c^{-1}h\in\mathcal U\) and
\[
\|h_c^{-1}h-1\|\le\|h_c^{-1}\|\|h-h_c\|
=\|h_c\|\|h-h_c\|\le1 .
\]
The subgroup ball is thus covered by left translates of
\(\{h\in\mathcal U:\|h\|\le2\}\). Since \(r\le b^3\) and
\(T\ge b^{45n}\), we have \(1+2R_0^2\le T^5\).
Pulling the subgroup Haar measure back by conjugation gives
\(|\Omega_{10r^2}|\le T^{10r^2}|\Omega_0|\).
The ball \(\Omega_0\) contains a neighborhood of the identity,
so some \(i<10r^2\) has
\(|\Omega_{i+1}|\le T|\Omega_i|\).

Take \(\Omega=\Omega_i\). In a nonempty tube slice fix
\(u_0y=s_0z_0\). For any other \(uy=sz\) in the slice,
\(s^{-1}uu_0^{-1}s_0=zz_0^{-1}\) belongs to \(\mathsf U^0\)
and has norm at most \(T^2\). Its conjugate by \(d_0^{-1}\)
differs from the identity by at most \(r^2/T^4\). Therefore
\[
\|d_0^{-1}uu_0^{-1}s_0d_0\|
\le(i+2)(1+r^2/T^4)\le i+3 .
\]
The slice lies in a right translate of \(\Omega_{i+1}\)
and is bounded by its Haar volume. On the tube itself
\(\|y\|\le(i+2)T^{12\varrho+1}\le T^{12\varrho+3}\le P^{20}\).

Take \(t=a_R(uh)^{-1}\), with \(u\) uniform in \(\Omega\) and
\(h\) uniform in \(H_0\). To see the support assertion set
\(w=(uh)^{-1}y\). Its inverse frame is bounded by \(R\).
The cut condition supplies \(v\in\mathsf U\) with
\(\|v\gamma_Z w\|\le R\). The frame matrix \(L_v\) on \(F\)
is upper unitriangular and
\[
Z'=Z(v\gamma_Z)=L_v^{-*}Z,\quad
\Delta(Z')=\Delta,\quad |Z'_{ab}|\le R^2 .
\]
Thus \(\|(Z')^{-1}\|\le Q\). Equation
\eqref{eq:real-inverse-section} and this transformation of \(Z\)
give
\[
w^{-1}F'D_Z
=(v\gamma_Z w)^{-1}F\,(Z'^*)^{-1}
-w^{-1}F B_{Z^*}.
\]
This bounds the opposite isotropic columns of \(w^{-1}\) by
\(4\sqrt n RQ^2\). The operator \(1-J\) is supported on the
span of the frame and its opposite. Unitarity, in the form
\(w^{-1\,*}Jw^{-1}=J\), bounds \(\|w\|+1\) by \(8n\) times
the largest norm of one of these columns or a frame column.
Hence \(\|w\|\le Q^5=T\), and \(y\in A_\gamma\).

Fix \(u\in\Omega\) and \(h\in H_0\), and let
\(g(Z')=\gamma_{Z'}(uh)^{-1}\). Use a cube \(\mathcal Q\)
based at \(Z\), with side \(\epsilon=P^{-8}\) in each of
the \(2n^2\) real coordinates. It lies in the \(P^{-6}/2\)-ball,
since its displacement has norm at most \(2n^2P^{-8}\).
Write
\[
H_w(Z')=\int a_w(y) D_wW(g(Z')y)\,dy ,
\]
where \(a_w\) is supported in the tube, is independent of \(Z'\),
and \(|a_w|\le|a_0|\). The initial word is empty. Differentiation
under the integral follows from compact support and smoothness.
The right derivative is determined by
\[
(y^{-1}g^{-1}\partial g\,y)_{ab}
=\sum_{c,d}(y^{-1})_{ac}(g^{-1}\partial g)_{cd}y_{db}.
\]
Use \((y^{-1})_{ac}y_{db}/P^{40}\) in the new tests, which still
satisfy the same bounds. The exterior coefficients are bounded
by \(P^{112}\), since
\[
P^{40}\|g^{-1}\partial g\|
\le P^{40} P^{40} P^{12}(4P^{18}) \le P^{112}.
\]
Here \(\|uh\|,\|(uh)^{-1}\|\le P^{20}\) by the tube bound
and the real compact isometries.

For each coordinate use the Hilbert-valued inequality on an
interval of length \(\epsilon\):
\[
\|H(0)\|^2\le
2\epsilon^{-1}\int_0^\epsilon\|H(t)\|^2\,dt
+2\epsilon\int_0^\epsilon\|H'(t)\|^2\,dt.
\]
It follows from the fundamental theorem of calculus and
Cauchy--Schwarz. The derivative is a sum of at most \(r^4\)
terms \(H_{w'}\) with word length increased by one.
Cauchy--Schwarz bounds its square by
\(r^4P^{224}\sum_{w'}\|H_{w'}\|^2\).
Replace the coefficients by these bounds before advancing
to the next coordinate. Each step contributes total weight
at most \(2P^8+2P^{-8}r^8P^{224}\le P^{241}\).
The iteration bounds the square at \(Z\) by a nonnegative
linear combination of integrals over \(\mathcal Q\), of total
weight at most \(P^{482n^2}\), with \(|w|\le2n^2\).

For each such integral, use the Haar density of
Lemma~\ref{lem:real-cell-Haar}, with
\(\Delta(Z')\ge\Delta/2\). Disintegration by \(\mathsf U^0\)
removes the left Haar factor, equivalently by inserting a
density of mass one on each fiber. The left compact factor
acts unitarily and has probability mass one. The squared
convolutions are invariant under left \(\mathsf U\), by
Bessel covariance and right differentiation.
One can enlarge \(\Omega\) to the full right unipotent
coordinate for the nonnegative integrals. On each left
triangular orbit the set of matrices in \(\mathcal Q\)
has Haar measure at most \((2P^2)^{2n^2}\): if
\(Z_2=L^{-*}Z_1\) for two such matrices, then
\(L^*=Z_1Z_2^{-1}\) has entries bounded by \(P^2\).
The measure in those upper entries is the triangular Haar
measure of the frame coordinates. Thus passage to
\(\mathsf U\backslash G\) costs at most this factor.
With \(L\le4b^2+4r\) from the weight bounds above,
\((r+1)^4(L+r+1+2n^2)\le b^{19}\le P\), so
\eqref{eq:real-derivative-Schur} applies.
Its factor is at most \(P^{4n^2}\).
The product of the Sobolev, triangular and Schur factors
is at most \(P^{492n^2}\), so in particular
\[
\begin{split}
&c_G(\Delta/2)^{k-1}\int_{\Omega\times H_0}
\left\|\int a_0(y)W(\gamma_Z(uh)^{-1}y)\,dy\right\|^2du\,dh\\
&\hspace{4em}\le P^{2000n^2}\frac{|I|}{d}\int |a_0(y)|^2\,dy
\end{split}
\]
for any bounded test \(a_0\) supported in the tube.

Apply this estimate with \(a_0=a\,\overline{W_j}\) and sum in
\(j\). Bessel covariance accounts for \(a_L\) and \(t\) by
constant unitary factors on the two tensor components. Thus
\(m_\gamma\) has Haar density
\[
\frac{P^{2000n^2}|I|}{|\Omega|d\,c_G(\Delta/2)^{k-1}}
{\bf1}_{A_\gamma}\|W(y)\|^2 .
\]
The tube orbital bound and the triangular
frame bound \((2P^{40})^{2n^2}\) give
\[
\int_{A_\gamma}\|W\|^2\le|\Omega|T(2P^{40})^{2n^2}|I|.
\]
This is \eqref{eq:real-cell-mass}, since
\(P^{2000n^2}T(2P^{40})^{2n^2}\le M_1^{10^5n^4}\).
