---
type: lemma
title: "Mass bound for the frame"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.1, eq. (F.1), pp. 85-86"
depends_on: [hermitian_genus_mass_ratio]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_f_open_cell]
---
Choose a generator $\omega$ of the different as in the fitted
measures, and put $w_v=|\omega|_v$ at each complex place
(one ordinary modulus for each conjugate pair). Then
$\prod_v w_v=a_0^f$. The mass assigned to the unit sphere in
rank $i+1$ is
$s_{i+1,v}=(2\pi)^{i+1}/(w_v^{i+1/2}i!)$.
Put $P=N^{kf}\prod_{i=k}^{r-1}\prod_v s_{i+1,v}$.
Then

$$
\frac{P m_r}{N^{kf}m_k}
=\prod_{i=k}^{r-1} L_F(i+1,\chi^{i+1}).
$$
and, at the constructed scales,

$$
Pm_r\le (1+b^{-9})(N^k-1)^f m_k . \tag{F.1}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For real $s\ge3$, the Euler products give
$|\log L_F(s,\chi^l)|\le f\log\zeta(s)\le 2f\,2^{-s}$.
The last inequality follows by bounding the terms after $2^{-s}$
by $\int_2^\infty t^{-s}dt$. Hence the logarithm of the displayed
product is at most $2f\,2^{-k}$ in absolute value.
At the constructed scales, $2f\,2^{-k}+2f/N\le \log(1+b^{-9})$
eventually: $f$ is polynomial in $x$, $k\asymp x^5$,
$\log b\le x^\eta+1$, and $\log N\ge m\log b$ with
$m\ge\sqrt{x}$.
Using $-\log(1-N^{-k})\le 2/N$, we obtain *[the display that follows in the source is the one stated above]*
