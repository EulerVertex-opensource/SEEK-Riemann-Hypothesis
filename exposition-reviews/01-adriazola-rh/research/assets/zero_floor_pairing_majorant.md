---
type: lemma
title: "The zero-floor pairing identity and majorant"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix B.1, \"The zero-floor pairing and its normalization\", p. 69"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_b_shells]
---
Let $K_M\subset Z\subset K$ be a compact open intermediate group, $a_Z(x)=\int_Z\chi_M(yxy^{-1})\,d\mu(y)$, with $\chi_M$ extended by zero off $UK_M$. Let $\eta$ be Haar measure on $U$, let $u_F=\eta(U\cap K_M)$ and
let $d\dot y$ be quotient measure on $U\backslash G_{\rm loc}$,
normalized by $d\mu=d\eta\,d\dot y$. Write
$V_c(y)=\chi_M(yc^{-1})$ for $K_Mc\in K_M\backslash Z$, and
$H_x(y)=\sum_c\overline{V_c(y)}V_c(yx)$. Then

$$
a_Z(x)=u_F\int_{U\backslash G_{\rm loc}} H_x(y)\,d\dot y .
$$
Consequently $|a_Z(x)|^2\le u_F^2P_Z(x)$ for the zero-floor majorant $P_Z$ (the first geometric input of Appendix B).

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

In fact, if $u y\in K_Mc$, the two coordinates at $c$ have the
common phase $\chi_M(u^{-1})$. Their product after conjugating the
first equals $\chi_M((uy)x(uy)^{-1})$ by right $K_M$-invariance.
For fixed $y,c$ the set of such $u$ is empty or one right coset
of $U\cap K_M$ within $U$. Its measure in the latter case is $u_F$,
as $U$ is unimodular. If the set is empty then $V_c(y)=0$.
Partitioning $\{u:uy\in Z\}$ by these cosets and applying the
quotient integral formula gives the identity. All coordinates are
bounded with compact support modulo $U$.
In the frame integration coordinates of the filling let $d\theta_0$
be the first floor measure and $d\theta_{>0}$ the measure of the
remaining floors, so $\dot y$ is represented by $y'\sigma$ with
measure $d\theta_{>0}(y')d\theta_0(\sigma)$ on $U$-invariant
integrands. At zero floor the two heads coincide, and the definition
of the majorant therefore reads

$$
P_Z(x)=
\left(\int\left|\int H_x(y'\sigma)\,d\theta_{>0}(y')\right|
\,d\theta_0(\sigma)\right)^2 .
$$
The triangle inequality now gives $|a_Z(x)|^2\le u_F^2 P_Z(x)$,
the first input of Appendix B, with coefficient one
for these normalized floor measures.
