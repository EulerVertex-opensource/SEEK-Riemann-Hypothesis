---
type: proposition
title: "Compression identity for a single lift"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, eq. (11.4), pp. 44-45"
depends_on: [target_dimension_bound, trace_comparison_consequences]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_c_g_gluing_exchange, hypothesis_c_i_target_multiplicity]
tags: [part2_determinant, section11_lower_determinant]
---
Fix $j\in[1,m]$. Let $T_\vartheta$ denote the stage-$j$ theta lift with twist $\vartheta$ restricted to the good forms of the rank-$r$ hermitian space $W_j$ of signature $(k+j-1,m-j)$. All these
sources have dimension $d_T$ by the identity-operator case of the
trace comparison in Appendix C. Define $Z_j(\eta)=\det(T_{\eta^j}^*T_{\eta^j})$.
The comparison operator is

$$
U_\vartheta=G_0 h_j^2 g_\vartheta g_\vartheta^* ,
$$
where $g_\vartheta$ is the gluing map from tuples of forms on the
smaller definite space $V^\circ$ and $h_j$ is the hook number of its
negative Weyl shape. Set $A_{\rm gl}=fmbL^2$.

Under input G, $c'_\vartheta g_\vartheta^*T_\vartheta=\Pi_j$ is independent of $\vartheta$ and injective, $\rho_\vartheta=|c_1'|^2/|c_\vartheta'|^2\ne0$, and

$$
\frac{Z_j(1)}{Z_j(\eta)}
=\frac{F_{\eta^j}}{F_1}\rho_{\eta^j}^{-d_T}. \tag{11.4}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Input G gives the seesaw pairing with a tuple $\zeta$ as the sum
over kernel choices $i$ of fixed nonzero $c_i$ times the integral
of $y(g)\,F_i(g)\,\theta^\circ(g,\zeta_i)$, where $F_i$ is the
carrier factor and $\theta^\circ$ the complementary block kernel.
This formula is independent of the twist after multiplication
by $c'_\vartheta$. Testing against tuples supported in one block
shows that a vector killed by the resulting map has zero pairing
with each of these products. The products-spanning input says
precisely that such a good vector is zero. In particular the map
$c_\vartheta' g_\vartheta^*T_\vartheta=\Pi_j$
is independent of $\vartheta$, with $\Pi_j$ injective, and
the quotient $\rho_\vartheta$ of the twisted to untwisted product of
Hecke values satisfies
$\rho_\vartheta=|c_1'|^2/|c_\vartheta'|^2\ne0$.
Hence, for the source inner product,

$$
T_\vartheta^*U_\vartheta T_\vartheta
=\rho_\vartheta U^\circ,
\qquad U^\circ=G_0h_j^2|c_1'|^{-2}\Pi_j^*\Pi_j>0.
$$
Writing $C_\vartheta$ for the compression
$P_{j,\vartheta}U_\vartheta|_{E_{j,\vartheta}}$ and
$F_\vartheta=\det C_\vartheta$, we have

$$
Z_j(\eta) F_{\eta^j}=\det(U^\circ)\rho_{\eta^j}^{d_T}.
$$
Indeed relative to an orthonormal basis of the image,
$T^*UT=T^*C T$, so determinants multiply, and $\det T^*T=|\det T|^2$.
All factors are nonzero by positivity of $U^\circ$ and injectivity.
Division by the untwisted identity gives *[the display that follows in the source is the one stated above]*
