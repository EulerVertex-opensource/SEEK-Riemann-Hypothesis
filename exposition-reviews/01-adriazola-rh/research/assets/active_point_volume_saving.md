---
type: lemma
title: "Depth at an active point away from the congruence subgroup"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix B.1, p. 69"
depends_on: [active_point_frame_recovery]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_b_shells]
---
In the setting of Proposition B.1, every active point at $x\notin K_M$ has some $i$ with $\operatorname{vol}(I_i)\le(\min_vq_v)^{-1}\le1/2$; the volume is $\prod_vq_v^{-v(c_{i,v})}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For $g,g'=gx$ and $w\in E_i^\perp$, call $w'$ a matching lift if

$$
w'-w\in E_i,\qquad g^{-1}w\in L,\qquad
g'^{-1}w'-g^{-1}w\in ML .
$$
Define $I_i$ to be the set of values $h(e_i,w)$ for $w$ admitting such
a lift.  At an active point there exist $u,v\in U$ such that

$$
C=ug\in K,\qquad C'=vg'\in K,\qquad C^{-1}C'\in K_M .
\tag{*}
$$
Indeed the finite Bessel vector at $y$ has coordinates
$\chi_M(yc^{-1})$ indexed by $c\in Z/K_M$. A nonzero inner product at
$g,g'$ gives one coordinate in which both entries are nonzero. Its
support is $U K_M$, so one can choose $u,v$ with
$ugc^{-1},vg'c^{-1}\in K_M$; now use $c\in K$ and normality.

In particular every active point at $x\notin K_M$ has some $i$ with
$\operatorname{vol}(I_i)\le 1/2$. More precisely the volume is
$\prod_v q_v^{-v(c_{i,v})}$, where $q_v$ is the residue cardinality,
so $1/2$ can be replaced here by $(\min_v q_v)^{-1}$.
This establishes the second geometric input for the stated finite
unimodular model. Converting this depth into a high power of the
volume saving still requires the correlation and integration estimates in the remaining inputs.
