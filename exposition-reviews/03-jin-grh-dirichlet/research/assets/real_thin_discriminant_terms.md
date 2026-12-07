---
type: proposition
title: "Near terms of small discriminant"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 1196-1202 (\\label{prop:real-thin-class})"
depends_on: ["real_near_packing", "real_volume_kernel", "text_bessel_integrals_at_the_real_places_5"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_definite_weights", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "prop:real-thin-class"
---

\label{prop:real-thin-class}
Let \(\gamma\) be a near term of level \(j\) whose discriminant
is at most \(N^fN_j^{\min}(\gamma)\).
The sum of the absolute cut integrals in its double coset
under \(\mathsf U^0_c(g),\mathsf U^0_{c'}(g)\) is at most
\(\nu\alpha_j(\gamma)\) of Appendix~\ref{app:local}.

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 1204-1313.*

Write \(\beta_c^0\) for \(\beta_c\) restricted to points in
the frame boxes and in the cut. Let \(m=\min(j,\varrho)\),
\(D_j^*=N_j^{\min}(\gamma)\), and \(i_L\)
be the index of the first \(m\) conjugate rows in the full
isotropic row lattice. For a term \(\delta\) in the class,
put
\[
\mathcal S(\delta)=\int
\beta_c^0(y)\beta_{c'}^0(\delta^{-1}y)
\prod_v\left(
\|V_v(y_v)\|^2
\left(\frac{v(y_v)}{v(\delta_v^{-1}y_v)}\right)^{k+n}
\right)dy.
\]
The sum of the \(\mathcal S(\delta)\) is bounded by
\begin{equation}\label{eq:real-one-sided-thin}
\nu d_I\,\tau^2(b^4g)^{-mkf}
(i_L/\sqrt{D_j^*})^{k+1}.
\end{equation}
To prove this, partition the terms by their middle blocks.
Their Gram matrices and reductions agree, and their middle
blocks differ by integral multiples of \(g\) times the full
isotropic rows of the common frame matrix. This follows
by multiplying on the left by a frame-fixing unipotent,
whose middle shear is an integral multiple of \(g\) on
the original class lattice. Multiplication on the right
fixes all the frame columns. Color each of the \(k+1\) middle
rows modulo the span of the first \(m\) rows, at a cost of
at most \(i_L^{k+1}\) colors. Within a color, the middle
difference has the form \(gL P_j\), where \(P_j\) consists
of the first \(m\) rows and the columns of \(L\) are integral
in the positive class lattice in their positive components.

Average the sum of the Schur weights over left real
frame-fixing unipotents with positive shear at \(v\) of
the form \(A_vD_v\), for \(A_v\) in the unit polydisc and
\(D_v=\diag(\pi g/(b\lambda_{v,a}))_{a<m}\).
This averaging costs no factor in \(\mathcal S\).
Indeed the sum of Schur weights is left
\(\mathsf U_c^0(g)\)-invariant, and
\(\beta_c=\omega_c\chi_c\) with \(\chi_c\) a cutoff for that
group. On each real \(\mathsf U^0\)-orbit insert its sum-one
identity before right translating the Haar integral by the
chosen shear. The other factors on the orbit are unchanged,
and the averaging polydisc has measure at least one.
After bounding the inner average, \eqref{eq:real-class-unfold}
gives \(\nu d_I\).

In a fixed color, the shifts of the averaging variable are
\((b/\pi)v(L)\), by the formula for the middle block under an
Eichler shear, with the frame scaling undoing the
\(\lambda_{v,a}^{-1}\) in \(D_v\).
After translating each integration variable the majorant in
Lemma~\ref{lem:real-volume-kernel} is the same throughout
the color, with \(a=m\), \(\theta=R_c\), and \(D=D_v\).
At a fixed point of the translated variables at most one
positive \(L\) contributes. Indeed the difference of two
of them would have Hermitian squared length in each column
at most \(k(2\pi/b)^2<1\) at every real place. Integrality of
this length on the class lattice forces it to vanish.
The remaining differences of the frame vectors lie in the
first isotropic block, a real subspace of dimension at most
\(2\varrho n f\). Lemma~\ref{lem:real-near-packing} therefore
costs at most \(b^{12\varrho n^3 f}\le\tau\) for their weights.

The product of the local absolute values of the scaled
leading determinants is
\[
\sqrt{D_j^*}\prod_{v,a<m}\lambda_{v,a}^2.
\]
Consequently the product of the right sides of
\eqref{eq:real-volume-kernel} is bounded by
\[
(D_j^*)^{-(k+n)/2}
\left(\prod_{v,a<m}\lambda_{v,a}^2\right)^{-n}
\left(\frac{(2\theta^2)^{j(k+n)}}{\theta^{2mk}}
\left(\frac{b^2}{\pi g^2}\right)^{mk}\right)^f.
\]
Use \(\lambda_{v,a}^2\ge N^{-1}\),
\(D_j^*\ge N^{-2f(j-m)}\), and \(N\le b^{60n}\).
The factors with exponent independent of \(k\), after removing
\((D_j^*)^{-(k+1)/2}\), cost at most \(b^{140fn^3}\).
If \(j=m\), the remaining \(2^{jk}\) is absorbed by
\((g/b^6)^{mk}\). If \(j=m+1=n\), the additional factor
\(\theta^{2k}=b^{(12n+4)k}\) is also absorbed, since
\(g/b^6\ge b^{14}\) and \(n\) satisfies the standing rank bound.
The factor \(b^{140fn^3}\) is at most \(\tau\).
With the colors and the packing bound this proves
\eqref{eq:real-one-sided-thin}.

By Cauchy--Schwarz the square of the absolute cut integral
for a term \(\delta\) is at most
\(\mathcal S(\delta)\mathcal S'(\delta^{-1})\), where the
prime interchanges the two classes. The volume weights are
reciprocal in the same variables. Apply Cauchy--Schwarz once
more to the sum and use \eqref{eq:real-one-sided-thin} on
both sides, with the right row index \(i_R\) on the other
side. The result is
\[
\nu d_I\tau^2(b^4g)^{-mkf}
(i_Li_R/D_j^*)^{(k+1)/2}.
\]
Here \(F_\gamma=N^fD_j^*/(i_Li_R)\).
Substitution reduces the comparison with \(\nu\alpha_j\) to
\(N^f\tau^{8-32m}E_1\le V_j\), since \(b^{kf}=\tau^4\)
and \(M_0N^{kf}d_I=E_1\). This follows from \(N^f\le\tau^5\)
for \(j\le\varrho\), and from \(E_0\ge\tau^{44}E_1\) for
\(j=n\). This proves the claim.
