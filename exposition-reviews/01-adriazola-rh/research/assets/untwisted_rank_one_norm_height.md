---
type: lemma
title: "Archimedean side of the rank-one ratio"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, eq. (11.6), p. 46"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, height_predicate, main_height, hypothesis_c_f_rank_one_values]
tags: [part2_determinant, section11_lower_determinant]
---
The $-A_0$ gain comes from the following two different sides
of a rank-one computation. Put
$J_0=\sum_\tau j(\kappa_\tau)$,
$S_{\Sigma}=\sum_\tau S(\kappa_\tau,\tau)$ so that
$A_0=J_0-S_{\Sigma}$. For a main pair $p$ of lift $j$, let
$\phi_\vartheta$ be its normalized rank-one lift to $U(2z)$
and $\phi_1$ the untwisted lift.

Under input F,

$$
\operatorname{ht}(\|\phi_1\|^2)\le B_0-J_0 . \tag{11.6}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

To bound the constant $\|\phi_1\|^2$, compare it to the lift of a
flat pair $q$ of the same rank and empty row. The integral algebraic
part $I_q$ of the flat value at trivial twist is integral everywhere
and equals $G_0\mathrm{denomBound}(q)^2\|\phi_{q,1}\|^2$.
For automorphisms fixing the base field, the single-lift norm formula
gives

$$
\log|\sigma\|\phi_{p,1}\|^2|
=C_\sigma+\epsilon_{p,\sigma}
+\sum_\tau j(l_\tau),\qquad
l_\tau=p.\mathrm{negWeight}(\tau)-z\ge\kappa_\tau .
$$
Here the constant is common to the two pairs,
$\epsilon_{p,\sigma}\ge-4f$ and
$\epsilon_{q,\sigma}\le4f$ with empty row $l_\tau=0$.
The same moduli of conjugates are realized by automorphisms fixing
the base field. Thus for the multiplier $I_q/\|\phi_1\|^2$
the common constant cancels, the finite budgets are zero and the
archimedean budget is at most
$x^{33}+8f-J_0\le B_0-J_0$. Therefore

$$
 \operatorname{ht}(\|\phi_1\|^2)\le B_0-J_0 .
$$

Here one uses monotonicity of $j$ on the
range in question, and bounds the fixed class and denominator
factors by $e^{x^{33}}$. These and the common-constant norm formula
are the numerical hypotheses in input F.
