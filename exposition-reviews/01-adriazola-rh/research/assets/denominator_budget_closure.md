---
type: proposition
title: "The local denominator budget closes"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.4, \"A uniform cohomological integer\", p. 79"
depends_on: [crystalline_allowance_sum, field_and_class_counts, uniform_odd_cocycle_integer]
uses_definitions: [admissible_datum, main_height]
tags: [appendix, appendix_d_finite]
---
Assume the uniform integer $O_*\le2^{4(C+t+3)^{27}}h_E$ controlling odd Tate-twist cocycles. Then $\log O_*\le x^{2000}$, the denominator error

$$
t v_\ell(O_*)+
\{8ft+2+(4t+1)h^{22}+h\}v_\ell(G_0).
$$
has weighted sum at most $x^{4000}$, the twist error has weighted sum at most $x^{999}$, and the sum of the defect allowance, $(1+2t)u_\ell$, the denominator error, $v_\ell(G_0)$ and $v_\ell(N_0)$, with logarithmic weights, is at most $B_0=fxbL^3/(mk)$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The first-order estimate uses one positive integer $O_*$ whose
normalized prime valuations control odd Tate-twist classes at all
torsion levels for $0\le e<t$, for coefficient DVRs containing the roots of unity of order $\exp((\mathbb Z/C\mathbb Z)^\times)$, with the unramified classes when
$e=0$. The required bound is
$O_*\le 2^{4(C+t+3)^{27}}h_E$; Section D.5 gives a classical derivation for the specified cocycle groups. With this bound, $\log O_*\le x^{2000}$
follows from $C\le x^{13}$, $t\le15x^5$, and the preceding
class-number estimate. The denominator-error valuation is exactly

$$
t v_\ell(O_*)+
 \{8ft+2+(4t+1)h^{22}+h\}v_\ell(G_0).
$$
As $h\le x^{48}$, the coefficient in braces is at most $x^{1100}$;
the sum of this error with logarithmic prime weights is therefore
at most $x^{4000}$. The twist error
$u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}$ has weighted sum
at most $x^{999}$ by the group-order estimate and
$\sum_{n\ge1} n2^{-n}=2$.

Adding the defect allowance, $(1+2t)u_\ell$, the denominator
error, $v_\ell(G_0)$ and $v_\ell(N_0)$ gives a sum with
logarithmic weights at most $B_0=fxbL^3/(mk)$.
Indeed the defect term divided by $B_0$ is at most
$16\cdot10^6e^{180}/L^2\le 1/2$, by $m^2\le4x$.
All other terms sum to at most $x^{4002}\le B_0/2$, since
$1\le f$, $k\le r+1\le4x^5$, $m\le2\sqrt{x}$, and
$b\ge x^{10^{12}}$. This closes the numerical estimate for
the local denominators with the asserted arithmetic inputs.
