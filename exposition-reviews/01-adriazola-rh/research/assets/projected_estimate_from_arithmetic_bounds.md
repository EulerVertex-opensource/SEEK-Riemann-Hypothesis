---
type: lemma
title: "Arithmetic bounds giving the projected inferior estimate"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.5, p. 95"
depends_on: [variable_projector_loss, precision_for_completing_family]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_f_open_cell]
---
In the setting of Proposition F.4, the bounds $h_i\le b^{-6}$, $a_i\le b^{-8}/2$ and $K_i\le2$ imply (10.2). On the constructed scales, if the bounds for $h_i,a_i$ hold, $K_i=O(b^{6-\delta})$ for a fixed $\delta>0$ already gives a loss $o((32bx^{202})^{-1})$, which suffices for the precision of Proposition 12.3.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Let $G=G_0\times G_1$ be the residue group at the two level primes. Regard
each factor as a subgroup of $G$. Write $X$ for the complex Hilbert space
with orthonormal basis indexed by the fitted classes and Bessel coordinates,
$d_X=\dim X>0$, and $Y$ for the principal-level target with its Petersson
metric. Write $C$ for the isomorphism from source forms to these coordinates.
If $J$ is the principal level, $\nu>0$ the fitted unipotent covolume and
$\Pi$ the Poincar\'e map, fix the single operator

$$
P=(\operatorname{vol}(J)\nu)^{-1/2}\Pi C^{-1},\qquad
q_g=P^*\rho(g)P ,
$$
where $\rho$ is the unitary residue-group action on $Y$. Both moment
inequalities use this $P$. The unfolding needed here identifies each block
of $q_g$ with the conjugate of its full amplitude sum divided by $\nu$.
At the level of scalars this follows from the fitted Petersson identity
with factor $\operatorname{vol}(J)$ for the unscaled map, since the inner
product uses two copies of the scaling factor. The period-to-series identity
and the Petersson identity for the actual fitted functions are hypotheses
of this identification. The source gives the
coordinate map and scaling and
the unfolded block identity.

Let $R\subseteq G$ be the reduced Bessel subgroup and $r$ its unitary
representation on $X$, extended by zero off $R$. Assume the fitted
equivariance $\rho(s)P=Pr(s)$ for $s\in R$. Set $E_g=q_g-r(g)$.
For $s\in R$ we then have
$E_{sg}=r(s)E_g$ and $E_{gs}=E_g r(s)$. Define nonnegative errors by

$$
h_R^2=\frac{1}{|R|d_X}\sum_{s\in R}\|E_s\|_{\mathrm{HS}}^2,\qquad
h_i^2=\frac{1}{|R|d_X}\sum_{g\in R G_i}\|E_g\|_{\mathrm{HS}}^2
\quad (i=0,1).
$$
For $t\in G_i$, assume the diagonal Bessel trace identity
$\operatorname{tr}r(t)=d_X\psi_i(t)$, with $\psi_i$ the reduced
unipotent character extended by zero outside its support. Write

$$
\overline\psi_i^{\,\mathrm{cl}}(t)
= |G_i|^{-1}\sum_{v\in G_i}\psi_i(vtv^{-1}),\qquad
K_i=\sum_{t\in G_i}|\overline\psi_i^{\,\mathrm{cl}}(t)|^2 .
$$
The character average is normalized; the sum defining $K_i$ is unnormalized.
Conjugating $t$ by $G$ gives the same average because the other factor
commutes with $t$. Hence the full-group bound (10.11) implies $K_i\le2$.

Write $e_i$ for the self-adjoint good central idempotent in $\mathbb C[G_i]$ and
$x_i=1-e_i=\sum_{t\in G_i}x_i(t)t$. Put $a_i=x_i(1)$ and
$Q=\rho(e_0)\rho(e_1)$. The coefficients of $e_0\otimes e_1$ at
$(g_0,g_1)$ are the products of the two sums over allowed label tuples
having a primitive member at their respective primes. Expansion sums over
precisely the good label families appearing in the actual target projector.
This proves equality of the two projectors, coefficient by coefficient, for
the same label idempotents. See the
tensor identity.

For example, the arithmetic bounds $h_i\le b^{-6}$, $a_i\le b^{-8}/2$
and $K_i\le2$ imply (10.2), since $h_R\le h_i$ and
$3b^{-6}+2b^{-4}\le5b^{-4}$ for $b\ge1$.
On the constructed scales, if the former bounds for $h_i,a_i$ hold, it
suffices instead that $K_i=O(b^{6-\delta})$ for a fixed $\delta>0$,
with uniform implied constants at the fixed parameters. Indeed the total
loss is $O(b^{-6}+b^{-1-\delta/2})=o((32b x^{202})^{-1})$ because
$\log x=o(\log b)$. This relaxes the character input specifically for
the projected inequality. The full moment still has its own hypotheses.
