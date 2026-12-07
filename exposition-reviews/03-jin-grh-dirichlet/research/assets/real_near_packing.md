---
type: lemma
title: "Near-packing bound at the real places"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 575-587 (\\label{lem:real-near-packing})"
depends_on: ["text_bessel_integrals_at_the_real_places_5", "text_spanning_at_the_principal_level"]
uses_definitions: ["def_automorphic_data"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "lem:real-near-packing"
---

\label{lem:real-near-packing}
Fix \(c,s\), real points \(y,y'\), and distinct labels
\((c'_i,\delta_i)\). Suppose that for every label of positive weight
one can choose \(\gamma_i\in\delta_i\mathsf U_{c'_i}(g)\) over
\((c,s,c'_i)\) such that \(\gamma_{i,v}^{-1}y_v\) is both in the frame
box \(\mathcal B_{R_B}\) and in \(\sigma\le R_c\) at every
infinite place. Suppose the frames \((y_v^{-1}\gamma_{i,v}F)_v\)
have differences in a real subspace of dimension \(D\).
For \(0\le w_i\le a\beta_{c'_i}(\delta_i^{-1}y')\),
\begin{equation}\label{eq:real-near-packing}
\sum_iw_i\le a b^{6n^2 D}.
\end{equation}

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 589-626.*

Two of the frames at distance less than \((NR_B)^{-1}\) in
the maximum column norm agree. Indeed, their scalar products with
the first frame differ from those of the base frame by quantities
which become algebraic integers in the rational frame. The scale
factor is at most \(N\), and the first frame has column norms at
most \(R_B\), so all the conjugates of these differences have
modulus less than one. They vanish by the product formula.
The middle negative coordinates and the opposite-isotropic
coordinates of the two rational frames therefore agree. Their
Gram matrices force the squared lengths of the differences in
the positive middle coordinates to vanish. Thus their difference
lies in the first isotropic block.

To control that last block, multiply by a real unipotent putting
the first relative point in the norm box \(R_c\). The resulting
coordinate difference is bounded by \(R_c/(NR_B)\). In the last
isotropic row the frame matrix of the real unipotent acts as the
identity on the difference. The corresponding rational entries
are integral and the frame rescaling costs at most \(b^{23\varrho}\).
The product formula applies because
\(b^{23\varrho}R_c\le R_B\). Removing this row gives the same
argument in the previous row, down to the first. Equality of the
frames puts the relative rational isometry in the pointwise
frame stabilizer. Its compact component identifies the two
definite classes, and is trivial at principal level by the
stabilizer calculation of Section~\ref{sec:spanning}. The relative
isometry thus belongs to \(\mathsf U^0_{c'_i}(g)\).

Within any fixed fiber of the frame map, the sum of the weights
is at most \(a\), by the cutoff identity, since the elements
\(\gamma_i^{-1}\delta_i\) lie in the corresponding rational
unipotent group and the labels are distinct. Distinct frame
values are separated by \((NR_B)^{-1}\) and lie in a ball of
radius \(2R_B\) in the translated \(D\)-dimensional space.
Disjoint balls of half the separation bound their number by
\((1+4NR_B^2)^D\le b^{6n^2D}\).
