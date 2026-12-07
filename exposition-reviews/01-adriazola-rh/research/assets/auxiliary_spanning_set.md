---
type: proposition
title: "Short auxiliary spanning set"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.5, eqs. (11.13)-(11.14), p. 50"
depends_on: [short_basis_at_free_level, final_class_stabilizers_trivial, dual_weyl_pairing_inverse, final_path_denominator]
uses_definitions: [admissible_datum, datum_spaces_and_maps, m_fold_twist_and_integrality, hypothesis_c_aux_auxiliary_path]
tags: [part2_determinant, section11_lower_determinant]
---
Under input Aux there is a scalar $\gamma(\eta)\ne0$, $\gamma(1)=1$, and a spanning set of $W$ independent of $y$, with

$$
|\gamma(\eta)|=N_\eta^{e'/2}
\prod_{i,j=0}^{m-1}T_{ij}(\eta), \tag{11.13}
$$
where $e'\in\mathbb Z$ is fixed, and $T_{ij}(\eta)$ is the
product of the $\delta$ ratios for the character $\nu_{i+1}\nu_{j+1}$
at $\eta^{j+1}$. Its tame character is nontrivial at the chosen
places, so each is a ramified-ratio product. The powers now use
$j+1$, not $j-i$. The spanning vectors $z$ have

$$
\gamma(\eta)\Theta_\eta z\in\mathcal L_{\eta,\iota}
\ ((N_\eta,\ell)=1),\qquad
\|\Theta_1z\|_\sigma^2\le\exp(2x_1^2b^2). \tag{11.14}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Here is the auxiliary construction reduced to its path-period
identities. For the final grid-level space apply the short-basis estimate
of §9.1 with the conductor integer in the different.
The grid's principal level is contained in the chosen level and its
rank $h_0$ is at most $2n_m$, giving trivial stabilizers by the
argument above. The weight has at most $b r^4$ boxes. With
$D_0$ the conductor integer, the numerical specialization is
$6(h_0 f+b r^4)\log(6D_0(fh_0)^2)\le x^{99}b^2$.
Transport through the algebraic realization at the last grid vertex
gives spanning forms all of whose conjugate values have squared
Weyl norm at most $e^{x^{99}b^2}$. There is a fixed onto map $R$
from this space to principal forms on $Y_0$. Pairings at the end
of the chain against a dual Weyl vector $v$ have the expression

$$
v^t M_{\rm dual}
\frac{c_\eta}{c_1}\Theta_\eta R\varphi(g)
=\beta\,\mathcal P_\eta(\varphi,g,v).
$$
Here $\Theta$ in this identity denotes the chain on all principal
forms, $\mathcal P_\eta$ the last-path period (with one factor
a Weyl-valued delta form), and $|c_\eta/c_1|$ is the right side
of (11.13). The path data arise by carrying the first
path through all $m^2$ turns; their scalar moduli multiply. The
fixed dual hook number $h>0$ controls recovery from pairings.
There is a single integer $N\ne0$, of size at most
$e^{x^{99}b^2}$, clearing the period denominators for all allowed
twists on integral inputs. The period bound at trivial twist is

$$
|\sigma\mathcal P_1(\varphi,g,v)|
\le e^{x^{200}b^2}\|\sigma v\|_{\rm Weyl}
\sqrt{B}
$$
when every conjugate value of $\varphi$ has squared norm at most
$B$. These are the path-period and dual-model inputs Aux in
§11.8. Rescale all inputs by a fixed $s\ne0$:
if $\beta\ne0$, take $s=hN/\beta$, else $s=1$.
The rescaled pairings are $hN\mathcal P_\eta$ or zero. The normalized dual model in input Aux has the following two properties. The integral dual-pairing matrix $M_{\rm dual}$ admits an integer
matrix $C$ with $CM_{\rm dual}=hI$ in the normalized dual model.
Testing the pairing against the $i$th row of $C$ gives
$h\zeta_i\in h\mathcal O_\iota$ for the lifted value $\zeta$.
Since $h\ne0$, every coordinate is integral, even at primes
dividing $h$. At infinity the dual model represents
$v\mapsto v^tM_{\rm dual}\sigma\zeta$ by a vector $w$ with
$\|w\|=\|\sigma\zeta\|$. Evaluate the bound at
$v=\sigma^{-1}w$ before conjugation. The resulting inequality is
$\|w\|^2\le hN e^{x^{200}b^2}\sqrt B\,\|w\|$.
The hook estimate $hN e^{x^{200}b^2}\le e^{x^{201}b^2}$ gives
squared Weyl norm at most $e^{2x^{201}b^2}B$. With
$B=e^{x^{99}b^2}$ this is at most $e^{x^{202}b^2}$.
The images $sR\varphi$ span all principal forms since $R$ is onto.
Apply the good projection multiplied by its fixed integral scalar
at the identity translate; it preserves integrality on the lifts,
is surjective onto $W$ and increases the logarithm of the conjugate
squared norm to at most $x^{99}+x^{202}b^2\le2x_1^2b^2$.
This yields (11.14) with $\gamma=c_\eta/c_1$.
