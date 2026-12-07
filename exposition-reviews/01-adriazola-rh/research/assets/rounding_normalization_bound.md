---
type: lemma
title: "Rounding the local gains into the scalar c_B"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.4, eq. (9.11), p. 24"
depends_on: [local_error_budget]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section9_short_forms]
---
The local divisibility theorem supplies errors $e_p\ge0$ with $\sum_{p\in F}e_p\log p\le U$ for every finite $F$. Let $\mathcal P'=\mathcal P\cup\{N\}$, and set

$$
q_p=\lfloor\gamma_p-e_p\rfloor,\qquad c_B=\prod_{p\in\mathcal P'}p^{-q_p}.
$$
Since $N\ge x_1$, $\gamma_N=0$. Rounding costs at most one copy of $\log p$ for each $p\in\mathcal P'$. Consequently

$$
\begin{aligned}\log c_B&\le-\mathfrak g+\sum_{p\in\mathcal P'}e_p\log p+\sum_{p\in\mathcal P'}\log p
\le-\mathfrak g+U+b,\end{aligned} \tag{9.11}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source justification (the local divisibility theorem supplies the errors $e_p$):

where $\sum_{p\in\mathcal P'}\log p\le\lceil x_1\rceil x_1+\log N\le b$ by admissibility. (Source note: Projection, rounding and normalization.)
