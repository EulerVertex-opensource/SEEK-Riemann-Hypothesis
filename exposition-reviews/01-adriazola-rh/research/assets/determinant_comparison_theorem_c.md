---
type: theorem
title: "Lower determinant comparison (Theorem C)"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.6, Theorem C, pp. 51-52"
depends_on: [integral_pairing_bound, chain_height_bound, auxiliary_spanning_set, auxiliary_scalar_height, height_predicate_calculus, chain_injectivity]
uses_definitions: [hypothesis_c_i_target_multiplicity, hypothesis_c_r_arithmetic_twists, hypothesis_c_g_gluing_exchange, hypothesis_c_f_rank_one_values, hypothesis_c_k_rallis_exchanges, hypothesis_c_aux_auxiliary_path, admissible_datum, index_le, covolume_le, main_height, datum_spaces_and_maps, m_fold_twist_and_integrality, height_predicate]
tags: [part2_determinant]
---
Assume the construction hypotheses I, R, G, F, K, Aux of Section 11.8 for the [admissible datum](../definitions/admissible_datum.md), and let $W$ be the good subspace on $Y_0$. Let $y_1,\ldots,y_n$ be independent in $W$,
$n\ge(1-4/b^2)d_T$, with $\operatorname{IndexLe}(y,\Delta)$
and $\operatorname{CovolumeLe}(y,c)$. Then

$$
d_T(H-3V)\le c+2\Delta. \tag{11.16}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The case $d_T=0$ follows from $n=0$, the empty Gram determinant
($c\ge0$) and the empty prime-set index bound ($\Delta\ge0$).
Suppose $d_T>0$. Extend the given ordered family to a basis
$w=(y_1,\ldots,y_n,z_1,\ldots,z_{n'})$ by choosing from the
auxiliary spanning set, with $n'=d_T-n$. Such an extension is
obtained by passing to the quotient $W/\operatorname{span}(y)$
and choosing a basis from the images of the spanning set.
The original family is unchanged. Let

$$
\mathcal G(\eta)=\det(\langle\Theta_\eta w_i,
\Theta_\eta w_j\rangle)_{ij}.
$$
A basis change from an orthonormal basis of $W$ shows
$\mathcal G(\eta)=Z(\eta)\det(\langle w_i,w_j\rangle)$: the Gram
matrix is congruent by its change-of-basis matrix.
In particular $\mathcal G(1)\ne0$ and
$\mathcal G(1)/\mathcal G(\eta)=Z(1)/Z(\eta)$.

For fixed $\iota$ at $\ell$, use matrices $U_\iota$ and
$U_{\bar\iota}$ from the index assumption, applying both at the
same twist $\eta=\eta_\iota$, allowed at both
identifications. Form the row transformations on the concatenated
family with blocks
$A_\iota=\operatorname{diag}(U_\iota,\gamma(\eta)I_{n'})$
and $A_{\bar\iota}=\operatorname{diag}(U_{\bar\iota},
\gamma(\eta)I_{n'})$. The auxiliary block need not be a matrix
over $\mathcal O_\iota$: it is its lifted vectors that are integral.
Both transformed lifted families are integral, for their
respective identification. By (11.1) all entries
of their mixed pairing matrix have $\iota$-norm at most one.
Its determinant is

$$
\overline{\det U_{\bar\iota}}\,\det U_\iota\,
|\gamma(\eta)|^{2n'}\mathcal G(\eta).
$$
The two index determinants have norms each at least
$\ell^{-e_\ell}$ because conjugation carries $\bar\iota$ back
to $\iota$. Using the ultrametric determinant bound gives

$$
\big|\,|\gamma(\eta)|^{2n'}\mathcal G(\eta)\,\big|_\iota
\le\ell^{2e_\ell}.
$$
Hence

$$
\operatorname{ht}(|\gamma(\eta_\iota)|^{2n'}
\mathcal G(\eta_\iota))\le2\Delta . \tag{11.17}
$$
The two determinant corrections account for the coefficient $2$ on the index.

At infinity, for each $\sigma$ the Gram determinant of the
concatenated conjugate frame is bounded by the product of the
Gram determinants of its two blocks, by Fischer's inequality
(or by taking the exterior product and projecting the added
vectors to the orthogonal complement of the first span).
Hadamard on the second block gives

$$
\det\operatorname{Gram}(v_\sigma(w))\le
e^{c+2n'x_1^2b^2}.
$$
To pass to the conjugate of the scalar $\mathcal G(1)$ we must not
assume that $\sigma$ commutes with conjugation. Put
$\sigma'=\mathrm{conj}\circ\sigma\circ\mathrm{conj}$.
Rationality of $G_{\rm cl}$ gives
$\sigma\mathcal G(1)=\det(v_{\sigma'}(w_i)^*G_{\rm cl} v_\sigma(w_j))$.
The determinant Cauchy--Schwarz inequality on the exterior power,
applied to the two wedge products, bounds its absolute value by
the geometric mean of the corresponding two Gram determinants.
Thus

$$
|\sigma\mathcal G(1)|\le e^{c+2n'x_1^2b^2}. \tag{11.18}
$$
Factor the same nonzero constant, at each $\iota$, as

$$
\mathcal G(1)=
(|\gamma(\eta_\iota)|^{2n'}\mathcal G(\eta_\iota))
(|\gamma(\eta_\iota)|^{-2})^{n'}
\frac{Z(1)}{Z(\eta_\iota)} .
$$
Apply the height bounds (11.17),
(11.15), (11.12) and then
(11.3) with (11.18):

$$
0\le c+2\Delta+n'(2x_1^2b^2+b)+d_T(b+V-H).
$$
There are at most $4d_T/b^2$ auxiliary vectors. Since
$4(2x_1^2+b^{-1})\le b$ by the admissible scales,

$$
n'(2x_1^2b^2+b)\le d_T\,4(2x_1^2+b^{-1})\le d_T b .
$$
The inequality $b\le V$ then absorbs both terms $d_T b$, proving
(11.16).
