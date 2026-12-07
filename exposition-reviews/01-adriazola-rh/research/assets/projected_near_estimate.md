---
type: lemma
title: "The projected inferior estimate (10.2)"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, eqs. (10.2), (10.11), pp. 35-36"
depends_on: [near_bessel_estimate, good_idempotent_mass_bound, finite_character_moment_factor_two]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f5_conjugacy_average]
tags: [part2_determinant, section10_spreading]
---
Assume the conjugacy-average bound (10.11) (input F5):

$$
\sum_{g\in G}|\psi_U^\natural(g)|^2\le2 . \tag{10.11}
$$
Then $\|(1-Q)\Pi_{\rm sc}\|_{\rm HS}^2\le4b^{-4}d_X$, and for every subspace $Z\subset X$

$$
\|Q\Pi_{\rm sc}\,\operatorname{pr}_Z\|_{\rm HS}^2 \ge \dim Z-5b^{-4}d_X. \tag{10.2}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For a complementary idempotent $x=1-e_i^{\rm pr}$, the convolution
$f(g)\mapsto\sum_{t\in G_i}x(t)f(gt)$ is an orthogonal projection
on the space of functions on $G$ with operator-valued entries:
it is the group algebra action of a self-adjoint idempotent.
Apply this to $E_g$ cut down to $\Omega_i$. On $R$
its value is $r_\psi(s)\sum_{t\in G_i}x(t)E_t$.
Using (10.8) and dividing by $|R|$ gives

$$
\left\|\sum_{t\in G_i}x(t)E_t\right\|_{\rm HS}^2\le b^{-12}d_X .
$$
For $t\in G_i$ the other prime component is the identity.
A diagonal Bessel term is a rational element of $U_{\rm Bes}\rtimes U(X_0)$
whose conjugate by its class representative is integral and reduces
to the identity at that other prime. Here $U_{\rm Bes}$ is the
unipotent radical of the Bessel subgroup. Its middle $U(X_0)$-block
inherits integrality and the identity reduction. By freeness at that
prime its rational part is the identity. Thus a diagonal term can
occur only if $t$ is in the image of the integral unipotents. In
that case translating the identity block by a unipotent representative
multiplies each diagonal entry by its reduced character $\psi_U(t)$.
Summing the $d_X$ entries gives $\operatorname{tr}r_\psi(t)=d_X\psi_U(t)$,
with $\psi_U$ extended by zero elsewhere.
Centrality replaces $\psi_U$ by its conjugacy average
$\psi_U^\natural$ in the trace sum. The local two-frame mass
estimate implies

$$
\sum_{g\in G}|\psi_U^\natural(g)|^2\le2 .
$$

This is input F5 below. The idempotent's self-adjointness and
idempotence give $\sum_t|x(t)|^2=x(1)$. By Cauchy--Schwarz the
Bessel trace contribution has absolute value at most
$d_X\sqrt{(b^{-8}/2)2}=b^{-4}d_X$.
The trace of the remainder has absolute value at most
$\sqrt{d_X}\,b^{-6}\sqrt{d_X}\le b^{-4}d_X$.
Since $\rho(x)$ is an orthogonal projection,

$$
\|\rho(x){\Pi_{\rm sc}}\|_{\rm HS}^2
=\operatorname{tr}({\Pi_{\rm sc}}^*\rho(x){\Pi_{\rm sc}})\le2b^{-4}d_X.
$$
The two good projectors commute. The squared norm missed by
their product is at most the sum missed by the factors
(orthogonal decomposition with respect to one factor).
Hence $\|(1-Q){\Pi_{\rm sc}}\|_{\rm HS}^2\le4b^{-4}d_X$.
Subtract this from the inferior estimate following
(10.9), on any subspace $Z$, to obtain (10.2).
