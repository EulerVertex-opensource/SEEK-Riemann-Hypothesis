---
type: lemma
title: "Height of the compression determinants"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, eq. (11.5), p. 46"
depends_on: [glued_tight_frame, single_lift_compression_identity, regular_twist_existence]
uses_definitions: [admissible_datum, datum_spaces_and_maps, height_predicate, regular_twist_family, hypothesis_c_g_gluing_exchange]
tags: [part2_determinant, section11_lower_determinant]
---
With $A_{\rm gl}=fmbL^2$, under inputs G and R (regularity), $|\sigma F_1|\le e^{3d_TA_{\rm gl}}$ for all $\sigma$, $|F_{\eta_\iota^j}|_\iota\le e^{d_Tr\beta_{j,\ell}}$, and

$$
\operatorname{ht}(F_{\eta_\iota^j}/F_1)
\le d_T(3A_{\rm gl}+rB_0). \tag{11.5}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

At the trivial twist use the tight frame at the unshifted
representatives. Its conjugate squared tuple norms are at most
$h_j^2$. Let $B$ be the set of tuple-coordinate blocks, $I$ the
frame indices; the gluing and counting estimates are

$$
\|g_1 v\|_\sigma^2\le e^{2A_{\rm gl}}\|v\|_{\sigma,\mathrm{tuple}}^2,\qquad
|B|(|I|G_0 h_j^2)^2\le e^{2A_{\rm gl}}.
$$
For the cardinality estimate put $N=|B|$ and let $C_f$ be the
number of column fillings for the negative shape. The frame has
$|I|=NC_f$. The class and hook estimates of input G give
$(NG_0)^2\le e^{A_{\rm gl}}$, $C_f,h_j\le e^{x^{999}}$. Since
$N\le e^{A_{\rm gl}/2}$ and $6x^{999}\le A_{\rm gl}/2$,

$$
N(NC_fG_0h_j^2)^2\le
\exp(A_{\rm gl}/2+A_{\rm gl}+6x^{999})\le e^{2A_{\rm gl}}.
$$
For $S=e^{2A_{\rm gl}}\|v\|_\sigma^2$, the conjugate coefficient of the
$a$-th frame member is at most $G_0h_j\sqrt S$ by Cauchy--Schwarz.
(The general automorphism changes conjugation to its conjugated
automorphism; the frame bound holds for both.) By triangle inequality
each block of the resulting tuple has norm at most
$|I|G_0 h_j^2\sqrt S$. Summing the squares over $B$ and gluing once
more bounds $\|U_1 v\|_\sigma^2$ by $e^{6A_{\rm gl}}\|v\|_\sigma^2$.
The projection on lifts, applied to a vector orthogonal to the false
lifts, is contractive for every conjugate norm; this uses the
algebraic characterization by the central idempotent and the
Hecke polynomial kernel, not continuity of $\sigma$.
Consequently, for an eigenvector $v\ne0$ of $C_1$ with eigenvalue
$\lambda$, $|\sigma\lambda|^2\|v\|_\sigma^2\le
e^{6A_{\rm gl}}\|v\|_\sigma^2$. The determinant is the product of roots
of the characteristic polynomial with multiplicities, yielding

$$
|\sigma F_1|\le e^{3d_T A_{\rm gl}}.
$$
At a local identification use $\vartheta=\eta_\iota^j$ and
the clearing operator from regularity. Then $\Lambda_\iota
C_\vartheta$ preserves the integral module of its image. An
eigenvector can be scaled into that module with at least one
transported coordinate of norm one: take the finitely many class
values at representatives integral above $\ell$, take the maximum
of the coordinate norms in the local Weyl model and scale by the
inverse of a coordinate attaining it. Every eigenvalue is therefore
integral. By the product of eigenvalues and the bound on
$\det\Lambda_\iota$,

$$
|F_{\eta_\iota^j}|_\iota\le e^{d_T r\beta_{j,\ell}}.
$$
In (11.2) take multiplier $F_1$, archimedean budget
$3d_T A_{\rm gl}$, and finite budgets $d_T r\beta_{j,\ell}/\log\ell$.
This proves *[the display that follows in the source is the one stated above]*
