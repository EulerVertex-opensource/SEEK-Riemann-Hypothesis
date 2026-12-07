---
type: lemma
title: "Haar measure on the real open cell"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 701-711 (\\label{lem:real-cell-Haar})"
depends_on: ["text_bessel_integrals_at_the_real_places_9"]
uses_definitions: ["conv_measures_and_lift_normalization", "def_automorphic_data", "def_haar_measures_on_unitary_groups"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "lem:real-cell-Haar"
---

\label{lem:real-cell-Haar}
On \(\Delta(Z)>0\) Haar measure is
\begin{equation}\label{eq:real-cell-Haar}
c_G\Delta(Z)^{k-1}\,dZ\,du_L\,du_R\,dh_R\,d\dot h_L
\end{equation}
in the coordinates \(u_Lh_L\gamma_Z(u_Rh_R)^{-1}\).
Here \(d\dot h_L\) is the invariant probability measure on
\(U(k)/U(k-1)\), using representatives in \(H_0\).
The law in \eqref{eq:real-cell-Haar} is independent of those
representatives.

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 713-756.*

The map from \(G\) to \(gF\) has stabilizer \(\mathsf U^0H_0\).
On the full-rank frame locus the Gram map \(C\mapsto C^*JC\)
is a submersion because \(C^*J\) is surjective. Coarea against
\(C^*JC=F^*JF\) is invariant under \(G\), whose elements have
complex determinant of modulus one. At \(F\), independent
skew-Hermitian coordinates on the frame block give factor \(2^{-n}\)
in the coarea measure: the diagonal Gram derivatives are twice
the real coordinate derivatives, and each off-diagonal block
is a shear with determinant one. The remaining coordinates are
the free complex entries. Haar measure on the full group and on
the stabilizer have densities \((\vol U(r))^{-1}\) and
\((\vol U(k))^{-1}\) at their identities in the corresponding
skew-Hermitian coordinates. Thus the quotient multiplies the
coarea measure by \(2^n\vol U(k)/\vol U(r)\).

In the coordinates \(CZ^{-1}=F A+E^*(1_\varrho,0)+P B\) with
the last row of \(A\) fixed to \(-e_n^{\mathsf t}\), the columns of \(P\)
span the positive middle space and \(E^*\) here denotes the
opposite isotropic frame. Write \(A_0\) for the leading
\(\varrho\)-square block, \(A_1\) for the top part of the last
column, and \(B=(B_0,B_1)\). The Gram equations are
\[
\begin{split}
A_0+A_0^*+B_0^*B_0&=-h_{<n}^*h_{<n},\\
A_1+B_0^* B_1&=-h_{<n}^*h_n,\qquad
\|B_1\|^2=1-|h_n|^2 .
\end{split}
\]
The column change from \(CZ^{-1}\) to \(C\) in the free
\(k+\varrho\) rows contributes \(|\det Z|^{2(k+\varrho)}\),
and the congruence on the Hermitian Gram constraint contributes
\(|\det Z|^{-2n}\). Integration in the symmetric part of \(A_0\)
and in the radial variable of \(B_1\) costs \(2^{-\varrho}\)
and \(d_Z^{2k-2}/2\) times sphere area, respectively. This
cancels \(2^n\), and the remaining power is
\((|\det Z|^2d_Z^2)^{k-1}\). The variables
\(B_0,\operatorname{skew}A_0\) have the stated unipotent Haar:
\(B_0\) is translated by the free complex block and
\(\operatorname{skew}A_0\) by the free skew block plus a shear.
The direction of \(B_1\) is the probability sphere law of \(H_0\),
whose unnormalized sphere area is \(2\pi^k/(k-1)!\).
This proves \eqref{eq:real-cell-Haar}.
