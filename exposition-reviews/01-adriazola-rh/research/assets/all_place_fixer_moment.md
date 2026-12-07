---
type: lemma
title: "Second moment on the fixer of all places"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, \"The global second moment\", p. 36"
depends_on: [near_bessel_estimate, open_cell_coefficient]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f6_open_reduction_moment]
tags: [part2_determinant, section10_spreading]
---
Set $\beta(g)=\|q_g\|_{\rm HS}^2$. This nonnegative
function is of positive type: it is the Gram correlation of the
operators $C_g$ from §10.1. In particular
$\beta(g)\le\beta(1)\le2d_X$.

We give the finite group argument that converts the local
main term into the global bound. At a chosen place above $p_0$,
a frame vector is a nonzero vector in the frame span, or in its
dual at the conjugate place. For a set $T$ of such places,
let $K_T\subset G$ fix one specified frame vector at each,
and let $s_T=\sum_{g\in K_T}\beta(g)$. Define
$D_{\rm fix}=b^{6k}$, $C_T=D_{\rm fix}^{-|T|}I_*$, and $x=b^{-4}$.
Call a reduction open if at some chosen place above $p_0$ all
the relevant leading minors of the frame pairing matrix are
nonzero. The open-link estimate (F6) bounds the normalized
link moment on $K_T$ intersected with the open reductions by
$(1+x)C_T$.

Then $\beta(g)\le\beta(1)\le2d_X$, $\sum_{g\in K_T,\,g\text{ open}}\beta(g)\le(1+4x)C_T$, and $s_T\le C_T$ when all places are fixed.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Since $I_0\le C_T$ by $b^{11kf}I_0\le I_*$, and
open reductions avoid scalar cosets, (10.10) gives

$$
\sum_{g\in K_T,\,g\text{ open}}\beta(g)
\le (\sqrt{1+x}+b^{-15})^2 C_T\le(1+4x)C_T.
$$
For the fixer at all $f$ places, the scalar-coset count is
at most $M^f|R|$, each term at most $2d_X$.
The scale bounds imply $8M^f I_0\le C_T$:
use $M\le b^{23}$, $8\le b$, $23f+1\le5kf$.
Off the scalar cosets, $z\ge p_0^f\ge b^{10f}$;
the link bound is at most $b^{-2kf}C_T\le C_T/8$,
and $b^{-30}I_0\le C_T/8$.
Using $(u+v)^2\le2(u^2+v^2)$ in (10.10),
the non-scalar contribution is at most $C_T/2$, while the
scalar contribution is at most $C_T/2$. Thus $s_T\le C_T$
when all places are fixed.
