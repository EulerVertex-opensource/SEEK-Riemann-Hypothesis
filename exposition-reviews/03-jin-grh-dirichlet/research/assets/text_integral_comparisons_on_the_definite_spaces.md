---
type: proposition
title: "Integral comparisons on the definite spaces"
status: draft
source:
  kind: "original"
  location: "sections/marked-scale.tex, lines 1-374 (running text of the manuscript)"
depends_on: ["text_a_period_under_one_lift", "text_characters_of_the_norm_one_torus", "text_hermitian_spaces_and_levels", "text_pairing_two_consecutive_arrows", "text_products_the_vacuum_and_finite_derivatives", "text_the_definite_expression_for_the_lifts", "text_the_finite_sum_in_an_unfolded_period", "text_the_integral_finite_data", "text_the_joint_highest_vectors", "text_the_lifts_at_finite_level", "text_the_two_projections_in_the_period_identity", "text_weights_and_measures"]
uses_definitions: ["def_class_sum_products_and_integral_lattice", "def_cyclotomic_field_and_place_sets", "def_definite_weights", "def_denominator_constants", "def_final_level_on_y_m", "def_finite_ideles_a_f_and_u_j", "def_finite_level_lift_data", "def_hermitian_spaces_x_j_y_j", "def_level_prime_n", "def_level_primes_g0_g1_and_pi_g", "def_nominal_order_and_labels", "def_split_prime_pi_n", "def_twist_and_composite_lift", "def_weights_and_harish_chandra_parameters", "def_weil_representation_data"]
tags: ["grh-manuscript", "sec-marked-scale"]
---

The assertions established in this passage of the running text (`sections/marked-scale.tex, lines 1-374 (running text of the manuscript)`, under the heading “Integral comparisons on the definite spaces”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Cited as a whole: `sec:short-integral-columns`.

Indeed \(L_*=O(fmn_mh_2)\le x^{60}\) for large \(x\).
The columns of height \(k\) shortened to \(k-1\), and
the height-one columns, make no contribution to \(L_*\).
Thus for the fixed Weyl Gram norms,
\begin{equation}\label{eq:short-branch-norm}
\|Jx\|^2\le e^{x^{70}}\|x\|^2,\qquad
q_v\ge a_{v,1}-2b .
\end{equation}
The second inequality follows from the formula for \(e_m(v)\)
and \(w_m(v)\le2b\). The normalized restriction
includes \(\prod_v v(\bar\pi_N)^{-q_v}\), so for every complex
conjugate its squared norm increases by at most
\begin{equation}\label{eq:short-branch-real}
\exp\!\left(x^{70}-\log N\sum_v q_v\right).
\end{equation}
The inequality for \(q_v\) retains the factor
\(-|A|a\log N\) in the real norm estimate.

The Fourier expansion of the indicator on the finite matrix
space on \(S_\iota\) has denominator dividing
\(N^{fn_jn_{j+1}}\). The translations in this expansion have
possible \(N\)-denominators only on \(\overline{S_\iota}\):
the additive character of a matrix entry at \(w\) is
represented by translation on its dual entry at \(\bar w\).
Let \(C_0=(1+\sqrt{-d})/2\). Take \(a_N=C_0-c\), with \(c\)
an integer having the same residue as \(C_0\) in the prime
of \(K\) induced by \(\iota\). The side \(\overline{S_\iota}\)
lies over that prime. Multiplication by \(a_N\) thus makes
all the translated entries integral above \(N\). The
conjugate \(\bar a_N\) is a unit at the induced prime because
\(\bar C_0-C_0=-\sqrt{-d}\) is a unit there. The ordinary
integral-jet estimate with parameter \(a_N\) incurs no
scaling loss, since both \(\bar a_Nd\) and \(\bar\pi_g\)
are \(\iota\)-units. The datum named by \(b_e\) therefore
multiplies gauges at \(D_j,D_{j+1}\) by at most \(N^{fb}\).
The transformed indicators commute with the level actions
by the last-column condition just proved: both source and
target reductions fix \(e\), and \(k^{-1}Tg\) maps \(e\)
to \(e\) precisely when \(T\) does.
This allows application of the plain class sum to the
transformed chain. After branching, on a ramified
\(\phi\) such that \({\mathfrak F}_0^{m/2}\phi\in L(D_0)\),
we have
\begin{equation}\label{eq:short-N-gauge}
\mathcal G_{Y_m,1}(B_{\vartheta,\Psi}\phi;h)\le N^{3mfb}.
\end{equation}

## Proof

*Transcribed verbatim: sections/marked-scale.tex, lines 1-374 (running text of the manuscript).*

\subsection{Integral comparisons on the definite spaces}
\label{sec:short-integral-columns}

Write \(K_j^X\) for identity reduction modulo \(\bar\pi_g\)
with last row fixed modulo \(\pi_N\) on \(X_j\). At \(j=0\)
the space is \(C\). Under \(\iota\colon \C\hookrightarrow\C_p\),
let \(w_v\) be the place induced by \(\iota\circ v\), and use
the truncated diagram \(\kappa=(a_{v,h})\) of
Section~\ref{sec:hermitian-spaces}. For a form of weight
\((\kappa,e_j)\) the transported Weyl lattice is measured by
\[
\mathcal G_{j,D_j}(F;g)=
\left\|\rho_{\kappa,e_j}
\left(\left(((gD_j)^{-1})_{\iota\circ\bar v}\right)_{v\in\Phi}\right)
\iota(F(g))\right\|_{\infty,p},
\]
where the norm is the maximum in the Weyl coordinates.
Rational covariance cancels a common left rational translation.
A right factor integral invertible above \(p\) preserves the
gauge by the integral Weyl action and its inverse. Multiplying
\(F\) by \(z\) multiplies the gauge by \(|\iota(z)|_p\).
Write \(L(D_0)\) for the columns of gauge at most one at all
\(gD_0\), so \(L(1)=C_\iota^{\rm int}\).

At a fixed \(\vartheta\), put \(q=\operatorname{N}\mathfrak q\).
The finite sum of Section~\ref{sec:seesaw} uses tuples
\(t=(t_j)_{0\le j<m}\) of Heisenberg translations in
\(\operatorname{Hom}(X_j,X_{j+1})(\A_f)\). Its coefficient function
\(\Psi\) has finite support, each supported \(\pi_gt_j\)
is integral away from \(qN\), and \(|\iota(\Psi(t))|_p\le 1\)
if \(p\nmid q\). The translated vector is
\[
v_j(t_j)=\rho_f(t_j)\kappa_0^{\,n_jn_{j+1}}\phi_j^0,
\]
where \(\phi_j^0\) is the standard vacuum and \(\kappa_0\) is its
rank-one integral normalization from
Section~\ref{sec:standard-theta-products}. Write \(B_{\vartheta,\Psi}\)
for the definite chain with this sum of data, followed by
restriction to \(Y_m\) and its normalized branching map.
With the common scalar \(c_{\rm ss}\) already included in \(Q_0\),
\eqref{eq:seesaw-definite} gives
\(B_{\vartheta,\Psi}z=\Theta_\vartheta Q_0z\) on \(C_N\).

For \(u_\infty=1\) a norm-one determinant character of weight
\(e(v)\) satisfies
\[
|\iota(\mu(u))|_p=\prod_v|u_{w_v}|_p^{-e(v)}.
\]
Indeed some \(u^{s'}\gamma\), \(\gamma\in E^1\), is integral
and in the kernel of the tame part, by finiteness of the
norm-one level class group. Then
\(\mu(u)^{s'}=\prod_v v(\gamma)^{e(v)}\) and
\(|\gamma|_{w_v}=|u|_{w_v}^{-s'}\). The determinant characters
are thus units on integral invertible matrices. The Weil
multiplier is a unit there as well: its absolute determinant
factor has valuation zero by the elementary divisors of
the translated lattice, and the remaining factor is a root
of unity. Thus the integral span of translated vacua with
\(\delta t_j\) integral above \(p\), for \(\delta\in\OO_K\setminus\{0\}\),
is stable under both integral unitary groups.

The incoming column and the summed tensor datum are
invariant under \(K_j^X\), so the finite class integral is a
sum over the corresponding double cosets, with trivial
stabilizers. If arrow \(j\) takes gauge at \(gD_j\) to gauge at
\(hD_{j+1}\) with factor \(p^{\epsilon_j}\), ultrametricity gives
\(p^{\sum_j\epsilon_j}\) for the chain. The same holds after
any linear operation on a datum commuting with its two levels.

At the last step, write \(\kappa=\gamma+\kappa'\), where
\(\kappa'\) counts the columns kept at their original
height and \(\gamma\) counts the columns shortened by one.
The target diagram is \(\kappa_Y(h)=\kappa'(h)+\gamma(h+1)\).
The branching map can be taken over \(\Z\) with operator
norm controlled by the heights at least \(k\) in the output.
We give the construction since the control on these particular
heights is used in the real norm estimate.

Let \(P_{\rm br}(Y)\) be the product of the leading column
minors on the source, taking the added row first for the
columns counted by \(\gamma\) and last for those counted by
\(\kappa'\). For a product of matrices \(X\) of rank
\(n_m-1\), consider
\[
P_{\rm br}\bigl(\diag(X^{\mathsf t},1)Y\bigr).
\]
If at each real place the last row of \(Y\) is
\((y,0,\ldots,0)\), expansion along that row gives a power of
\(y\) times a product of target minors. In the shortened
columns their row order is \(2,3,\ldots,n_m-1,1\); in the
other columns it is \(1,2,\ldots,n_m-1\). The target
matrix in these products is \(Y_0^{\mathsf t}X\), where
\(Y_0\) is the top square block of \(Y\).

For this product of target minors, split off the columns
of heights less than \(k\). These all come from shortened
columns. Write \(\beta\) for their diagram and \(\alpha'\)
for the diagram of the remaining columns. Put
\[
L_v=\sum_{h\ge k}h\,a^Y_{v,h},
\qquad L_*=\sum_{v\in\Phi} L_v,\qquad
c_*=\prod_{v\in\Phi} L_v! .
\]
The product in the \(\alpha'\)-variables multiplied by
\(c_*\) is the Gram covector of an integral Weyl vector.
Indeed the Weyl vectors embed in the tensor of the column
exterior powers by their evaluations on products of minors.
Integral straightening gives an integral embedding. Its norm
is one in the Gram normalization, which is seen on the
highest weight vector. A product of minors is a coordinate
covector in this tensor. On expanding the exterior powers
into antisymmetric tensors inside the tensor power of degree
\(L_v\), the orthogonal projection to the Schur type of
\(\alpha'\) is the central idempotent of the symmetric group.
Its coefficients have denominators dividing \(L_v!\) by
the character formula. It preserves the antisymmetric
tensors, and this sublattice is primitive because its
coefficients are integral alternating arrays. Multiplying
by \(L_v!\) therefore gives integral standard tableau
coordinates for the projected covector.

Consider the Cartan embedding of the target Weyl space into
\(V_\beta\otimes V_{\alpha'}\), dual to multiplication of
the polynomials of minors. It is an isometry, as follows
from the product highest vector of norm one. It is integral
by straightening and has an integral left inverse, since
each standard tableau product in the combined shape is
the product of its two subtableaux. In the two row orders
above, the first \(k-1\) letters of the cyclic order belong
to every column of \(\alpha'\). For each of these letters
its frequency in the product of minors is thus its
frequency in the extreme tableau of \(\beta\) plus the
number of \(\alpha'\)-columns. In a column tensor any
given letter occurs at most once per column. Under the
Cartan embedding the \(\beta\)-factor must therefore
contain each of these letters at least as often as its
extreme tableau. Their frequencies already exhaust its
degree, and their weight space is the one-dimensional
permuted highest weight space. Consequently the Gram vector
of \(c_*\) times the product embeds as the permuted highest
vector of \(\beta\) tensored with the integral Gram vector
for \(\alpha'\). The left inverse shows that the original
Gram vector is integral. Substituting \(Y_0^{\mathsf t}X\)
preserves this lattice because the Weyl matrices of the
polynomial representation have integral entries.

For general \(Y\), multiply each column by the first
last-row entry \(y\), then subtract from columns after the
first the first original column times their last-row entries.
The last row becomes \((y^2,0,\ldots,0)\); all leading-column
minors acquire the power of \(y\) given by their degree.
Cancel this monomial in the coefficient identity to see that
\(c_*P_{\rm br}(\diag(X^{\mathsf t},1)Y)\) has integral
Gram-vector coefficients in \(X\). Extract its standard
tableau coefficients in \(Y\) using distinct leading monomials
of coefficient one. This gives the integral branching matrix \(J\).

Substitution of \(\diag(h_v,z_v)\) into \(Y\) gives
\[
J\rho_{\kappa,e_m}\bigl((\diag(h_v,z_v))_{v\in\Phi}\bigr)
=\left(\prod_v z_v^{q_v}\right)
\rho_{\kappa_Y,e_m}\bigl((h_v)_{v\in\Phi}\bigr)J .
\]
Here \(q_v=e_m(v)+\sum_h\gamma_v(h)\) is the exponent specified
in Section~\ref{sec:hermitian-spaces}. The Gram adjoint of
\(J\) sends the target highest vector to the vector with
polynomial \(c_*P_{\rm br}\). This vector is nonzero.
Its norm is at most \(c_*\), since the product of the
two permuted highest polynomials is dual to an isometric
Cartan embedding. By irreducibility \(JJ^*\) is scalar on
the target, so \(\|J\|\le c_*\). The choice of \(J\) in
the seesaw is made with this normalization. Any proportionality
factor from the compact integral enters \(c_{\rm ss}\).

Indeed \(L_*=O(fmn_mh_2)\le x^{60}\) for large \(x\).
The columns of height \(k\) shortened to \(k-1\), and
the height-one columns, make no contribution to \(L_*\).
Thus for the fixed Weyl Gram norms,
\begin{equation}\label{eq:short-branch-norm}
\|Jx\|^2\le e^{x^{70}}\|x\|^2,\qquad
q_v\ge a_{v,1}-2b .
\end{equation}
The second inequality follows from the formula for \(e_m(v)\)
and \(w_m(v)\le2b\). The normalized restriction
includes \(\prod_v v(\bar\pi_N)^{-q_v}\), so for every complex
conjugate its squared norm increases by at most
\begin{equation}\label{eq:short-branch-real}
\exp\!\left(x^{70}-\log N\sum_v q_v\right).
\end{equation}
The inequality for \(q_v\) retains the factor
\(-|A|a\log N\) in the real norm estimate.

At \(p\ne N\) the scalar of the normalized restriction
is a \(p\)-adic unit and \(J\) does not increase the gauge.
At \(p=N\) take \(D_m\) with last diagonal coordinate \(N\)
at \(w\in\{\,\bar w_v:v\in\Phi\,\}\) dividing \(\pi_N\),
and \(1\) at the other places of that half, with conjugate
inverse-transpose coordinates on its opposite half.
For the \(v\)-component of the gauge, the last coordinate
of \(D_m\) and \(\iota(v(\bar\pi_N))\) have the same norm.
The product of their \(q_v\)-powers therefore cancels in
the normalized restriction. The same bound applies on
\(Y_m\). The target integral module is the intersection
with the space at the given final level. The source
lattice and the Weyl representations used to transport
the lattices are fixed before choosing \(\vartheta\).

\subsubsection*{The prime \(N\)}

Write \(P_N=\{w:w\mid\pi_N\}\), and let
\(S_\iota=\{\bar w_v:v\in\Phi\}\) at \(p=N\). Both are halves
of the split places, with the other half given by conjugation.
For \(S\subset S_\iota\), let \(U_j(S)\) denote the finite
unitary diagonal whose last entry is \(N^{-1}\) on \(S\)
and \(1\) on \(S_\iota\setminus S\). Set
\[
D_j=U_j(S_\iota\cap P_N)^{-1},\qquad U_j=U_j(S_\iota).
\]
Here and below diagonals on \(S_\iota\) are extended by inverse
transpose at the conjugate places. On \(S_\iota\) the conjugated
level \(D_j^{-1}K_j^XD_j\) has last column the last basis vector
modulo \(N\). At a place of \(P_N\) the conjugation divides the
bottom-left entries by \(N\) and multiplies the top-right
entries by \(N\). At the opposite place the same condition
comes from inverse transpose. Thus the conjugated level
has integral invertible matrices above \(N\).

Let \(R'_j(g)\) be right translation by \(D_jgD_j^{-1}\).
For the two consecutive Hom spaces, write \(b_z\) for the
indicator of integral matrices on \(S_\iota\) whose last
column modulo \(N\) is \(z\). For a matrix \(X\) in the integral
box let \(r_N(X)\) be its last row modulo \(N\). Define
\(c_z(X)=\psi_N(r_N(X)\cdot z)\) there and extend it by zero.
Here \(z\) ranges over the residue vectors of the
middle rank and
\(\psi_N(y)=\psi_0(-\widetilde y/N)\), with \(\widetilde y\)
a lift on \(S_\iota\) and \(\psi_0\) the additive character of
the finite vacuum. In the two arrows the simultaneous sum of
Section~\ref{sec:seesaw}, with both input vectors projected to
the \(N\)-vacuum, is the sum of the pairs named by
\[
b_z(TD_j),\qquad c_z(D'_{j+2}T'),\qquad
D'_{j+2}=U_{j+2}(S_\iota\setminus P_N)^{-1}.
\]
For this identity, on the part of \(S_\iota\) in \(P_N\) a
translated last column is integral precisely when the column
multiplied by \(N\) is integral and its reduction equals the
translation label. On the complementary part, inverse
transpose exchanges that condition with the condition on the
last row. Hence a single residue vector survives for each
pair of arguments. Its remaining Heisenberg phase is
\(\psi_N(r_N(D'_{j+2}T')\cdot z)\).
On the integral coordinates where the original \(N\)-vacuum
was imposed, all other factors are unchanged.

Use \(L_j[f]\) for the lift with the datum named by \(f\) and
transported by \((D_j,D_{j+1})\) in the Weil representation.
For the \(j\)-th edge with base-change character \(\chi_j\)
define
\begin{align*}
A_j(k)&=\prod_{w\in S_\iota}(\chi_j)_w(\det k_w)
|\det k_w|_w^{-n_j/2},\\
B_j(k)&=\prod_{w\in S_\iota}(\chi_j)_w(\det k_w)
|\det k_w|_w^{-n_{j+1}/2}.
\end{align*}
The norms \(|\cdot|_w\) in these factors are the normalized
local absolute values on \(E_w\). The action on named data is
\(A_j(k)B_j(g)^{-1}f(k^{-1}Tg)\) for \((g,k)\) at these places.
It follows by conjugating the two displayed named functions
that the operator of the pair is
\[
B_j(D_j) A_{j+1}(D'_{j+2})\,
R'_{j+2}(U_{j+2})\sum_z L_{j+1}[c_z] L_j[b_z].
\]
The two unitary characters after the rank shifts have the same
base change \(\chi_j\), since all \(n_j\) are even. They are
unramified at \(N\), so the translation law for integral
invertible matrices has no character factor.

For each \(w\in S_\iota\), a ramified column is in the image of
\(1-R'_0(u_w)\), where \(u_w\) is an integral scalar unit with
identity residue on the other components of \(S_\iota\).
The ramification at \(P_N\) implies this version because a
central translation on an opposite place is represented by
its inverse. Central equivariance for the two actions of the
same unit preserves these images through lifts with
\(b_e\), where \(e\) is the last basis vector. If \(z=0\) at
some \(w\), the operator \(L_j[b_z]\) is invariant under the
unit scalar on the source there, so its contribution
vanishes on that image. For every remaining \(z\) choose an
integral invertible change of coordinates taking \(e\) to
\(z\) modulo \(N\). Its actions between the two lifts cancel
by the transformation laws of \(b_z,c_z\). Each such term is
the same as the term for \(z=e\); their number is an integer.

For a residue vector \(y\) whose last coordinate is a unit on
\(S_\iota\), choose an integral invertible \(k_y\) with last
row and column both equal to \(y\) modulo \(N\). In each
residue field one matrix with these data is
\(y_{\rm last}^{-1}CC^{\mathsf t}\), with \(C\) the identity
with last column replaced by \(y\). Define
\[
{\mathfrak F}_j=
R'_j(U_j)\sum_{y:\ y_{\rm last}\ {\rm unit}}
\psi_N(y_{\rm last})R'_j(k_y).
\]
The change \(T\mapsto U_{j+1}^{-1}TU_j\) takes the
last-row indicator to the last-column indicator. Expanding
\(c_e\) into its last-row residue classes and using this
identity gives, on the ramified subspace,
\[
R'_{j+1}(U_{j+1})L_j[c_e]
={\mathfrak F}_{j+1}L_j[b_e]
=\gamma_j L_j[b_e]{\mathfrak F}_j,\qquad
\gamma_j=\frac{A_j(U_{j+1})}{B_j(U_j)}.
\]
Group the nonunit terms by the places where the last residue
is zero. Each such subsum is invariant under the source central
units at any of those places, and hence vanishes on the ramified
subspace. In the first identity the
last column of \(k_y\) gives the required vector, and in the
second identity its last row does. The operators
\({\mathfrak F}_j\) commute with the central units. Moreover
\({\mathfrak F}_0\) preserves \(C\). In fact if a conjugated
level element fixes the last column modulo \(N\), conjugating
it by \(U_0^{-1}\) gives an integral matrix preserving the
last row. Its action permutes the \(y\) with unit last
coordinate and preserves \(\psi_N(y_{\rm last})\).
At the other primes all these operators act through the
original level.

Since \(\det U_{j+1}=\det U_j\) on \(S_\iota\), the common
character cancels in \(\gamma_j\), and the remaining
factor is a nonnegative power of \(N\), so
\(|\iota(\gamma_j)|_N\le1\). For each of the two diagonal
character factors in a pair the bound is \(N^{2fb}\).
Indeed the norm-one character contributes at most
\(N^{2b}\) for each \(v\) by \(w_j(v)\le2b\), and the local
determinant absolute value to a negative half-rank
contributes a nonnegative power of \(N\). The iteration
moves the \(m/2\) operators \({\mathfrak F}_j\) to the initial
column at a total cost at most \(N^{2mfb}\). Its remaining
data, at every edge, are named by \(b_e\) and transported
by the corresponding \((D_j,D_{j+1})\).

The Fourier expansion of the indicator on the finite matrix
space on \(S_\iota\) has denominator dividing
\(N^{fn_jn_{j+1}}\). The translations in this expansion have
possible \(N\)-denominators only on \(\overline{S_\iota}\):
the additive character of a matrix entry at \(w\) is
represented by translation on its dual entry at \(\bar w\).
Let \(C_0=(1+\sqrt{-d})/2\). Take \(a_N=C_0-c\), with \(c\)
an integer having the same residue as \(C_0\) in the prime
of \(K\) induced by \(\iota\). The side \(\overline{S_\iota}\)
lies over that prime. Multiplication by \(a_N\) thus makes
all the translated entries integral above \(N\). The
conjugate \(\bar a_N\) is a unit at the induced prime because
\(\bar C_0-C_0=-\sqrt{-d}\) is a unit there. The ordinary
integral-jet estimate with parameter \(a_N\) incurs no
scaling loss, since both \(\bar a_Nd\) and \(\bar\pi_g\)
are \(\iota\)-units. The datum named by \(b_e\) therefore
multiplies gauges at \(D_j,D_{j+1}\) by at most \(N^{fb}\).
The transformed indicators commute with the level actions
by the last-column condition just proved: both source and
target reductions fix \(e\), and \(k^{-1}Tg\) maps \(e\)
to \(e\) precisely when \(T\) does.
This allows application of the plain class sum to the
transformed chain. After branching, on a ramified
\(\phi\) such that \({\mathfrak F}_0^{m/2}\phi\in L(D_0)\),
we have
\begin{equation}\label{eq:short-N-gauge}
\mathcal G_{Y_m,1}(B_{\vartheta,\Psi}\phi;h)\le N^{3mfb}.
\end{equation}
