---
type: lemma
title: "Row lengths of the weight diagrams"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.3, \"Row lengths\", eq. (9.7), p. 22"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height]
tags: [part2_determinant, section9_short_forms]
---
Let $J_i$ be the sum of $j$ over the row lengths of the weight diagrams for lift $i$, and $C_m=m\bigl[Aj(a)+k\sum_{\tau\in\Phi}j(\kappa(\tau))\bigr]$. Then

$$
\sum_{i<m}J_i\le C_m+U/2. \tag{9.7}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Write $n_i$ for the rank of $X_i$. In the diagram at place $\tau$ the comparison row lengths $r_{\tau,l}$ are $a\mathbf1_{\Phi_a}(\tau)$ for $l=0$, $\kappa(\tau)$ for $0<l<k$, and zero thereafter. The diagram estimate bounds the actual length by $r_{\tau,l}+e_l\le2a$, with

$$
e_l=h_0^2+\mathbf1_{l=0}(b+a/x_1).
$$
Each extra box increases the logarithmic factorial by at most $\log(2a+1)$. Since $2a+1\le b^2$ and $0\le\log(M/\Omega)\le23L$, it adds at most $25L$ to the jet size. Summing over rows and places gives

$$
J_i\le A j(a)+(k-1)\sum_\tau j(\kappa(\tau))
+25fL(b+a/x_1+n_i h_0^2).
$$
Put $X_*=\log x$. The admissible bounds $n_i\le n_m\le e^{11X_*/2+12}$, $h_0\le e^{40X_*+25}$ and $L\ge10^{12}X_*$ give $n_i h_0^2\le e^{171X_*/2+62}\le b$. Also $a/x_1\le b$. The total row error is thus at most $75mfLb$. Since $m\le2\sqrt{x}$, $a=xb$, and $L\ge128$, this is at most $faL^3/2=U/2$. Using $j(\kappa(\tau))\ge0$ to replace $k-1$ by $k$ proves *[the display that follows in the source is the one stated above]*
