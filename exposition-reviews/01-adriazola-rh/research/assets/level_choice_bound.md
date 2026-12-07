---
type: lemma
title: "The level prime matched to the weights"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.3, \"Choice of the level\", eq. (9.8), p. 22"
depends_on: [finite_gain_identity]
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height, signed_excess]
tags: [part2_determinant, section9_short_forms]
---
For an [admissible datum](../definitions/admissible_datum.md) (with $N$ in its logarithmic window),

$$
A\{m[j(a)-S_0]-a\log N\}\le32faL. \tag{9.8}
$$
In particular, by (9.5),

$$
C_m-Aa\log N\le H-m\mathcal T_D+2\mathfrak g+32faL.
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Let $w=f^{-1}\sum_\tau\log\kappa(\tau)$ and $\Gamma=\log(M\,\mathrm{rd}_E/(2\pi))$, where $\mathrm{rd}_E$ is the root discriminant. The CM period formula with the normalization of $c_1$ gives $\log(M/\Omega)=1+c_1+\Gamma$. The Stirling bound $\log(a!)\le a\log a-a+1+\tfrac12\log a$ and (8.1) therefore give

$$
j(a)-S_0\le a(w+\Gamma)+1+\tfrac12\log a.
$$
The lower endpoint of the admissible window for the level prime is $\log N\ge mw+(m-1)\Gamma-15L/2$. Subtract $a\log N$ after multiplying the preceding inequality by $m$. The terms $ma(w+\Gamma)$ cancel. As $m(1+\tfrac12\log a)\le aL$ and $\Gamma\le23L$, we obtain

$$
m[j(a)-S_0]-a\log N
\le m(1+\tfrac12\log a)+a\Gamma+\tfrac{15}2aL\le32aL.
$$
Multiplication by $A\le f$ yields *[the display that follows in the source is the one stated above]*
