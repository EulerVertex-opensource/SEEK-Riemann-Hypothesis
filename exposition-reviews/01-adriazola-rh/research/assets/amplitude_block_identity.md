---
type: proposition
title: "Blocks of the moment operator as amplitude sums"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, p. 33"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f1_period_series]
tags: [part2_determinant, section10_spreading]
---
Use the filling data of $D$, write $M=p_0p_1$, and let
$R\subset G=G_0\times G_1$ be the reduction of the Bessel subgroup.
Let $\delta$ be the product of the local Bessel formal degrees and
$\mu$ the mass of the genus of the standard definite rank-$r$
lattice. Put

$$
I_0=|R|d_X,\qquad I_*=d_X^2/(\delta\mu),\qquad q_g={\Pi_{\rm sc}}^*\rho(g){\Pi_{\rm sc}}.
$$
The class representatives $h_c$, cutoffs $\beta_c$ and vector
Bessel function $W$ are those in the filling data. Write
$\mathcal A(g;c,c')$ for the matrix

$$
\sum_{\gamma:\ h_c^{-1}\gamma h_{c'}\in K,\,
\operatorname{red}(h_c^{-1}\gamma h_{c'})=g}
\int \beta_c(x)\beta_{c'}(\gamma^{-1}x)
W(x)W(\gamma^{-1}x)^*\,dx .
$$
Here $K$ is the lattice stabilizer; the integral is on the
product of real unitary groups in the filling model. The sum is
over rational points. In the source orthonormal basis indexed
by $(c,i)$, the blocks of $q_g$ are these blocks divided by
$\nu$, with entrywise conjugation if the inner product is taken
linear in its second variable. In particular
$\|q_g\|_{\rm HS}^2=\nu^{-2}\sum_{c,c'}\|\mathcal A(g;c,c')\|^2$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source derivation (the source states that F1 is the fitted identification used here):

The unfolding giving this identity begins with the Petersson
product of two Poincar\'e series, unfolds the series belonging to
$(c,i)$ to its seed, and evaluates the other series at the
class point $h_c$ translated by a representative of $g$.
The finite support of the seed selects exactly the displayed
congruence condition, with factor $\operatorname{vol}(K_{\rm pr})$.
The real-homeomorphism change of variables produces the product
of the two cutoffs and Bessel functions. Scaling both series
by $(\operatorname{vol}(K_{\rm pr})\nu)^{-1/2}$ gives the factor
$\nu^{-1}$. F1 is the fitted identification of the period-defined $\Pi$
with this series and the normalized seed and block identities.
The absolute summability of the amplitude integrals used here
follows from the majorization in §10.5.
