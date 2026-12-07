---
type: proposition
title: "Split Hecke action on the lift of the constant"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix H.4, \"Split Hecke action on the lift of the constant\", pp. 114-115"
depends_on: [galois_line_main_pair]
uses_definitions: [admissible_datum, hypothesis_c_r_arithmetic_twists]
tags: [appendix, appendix_h_rank_one]
---
Put $N=2z$ and take a split $w\nmid\ell$ away from the level
and the conductor of a tame twist $\eta$. Write $q=\#k_w$.
Use the split Schr\"odinger model with local vacuum
$\mathbf1_{\mathcal O_w^{N\times1}}$. For a splitting character $a$
of rank $d$ its Frobenius factor is

$$
c_d(a)=q^{d/2}a(\varpi_w/\bar\varpi_w)\upsilon(\varpi_w)^{-d}
$$
with $\varpi_w$ interpreted as a local uniformizer idele, and
$\upsilon$ the unitary splitting Hecke character. Write
$\alpha=c_1(a_W)$ and $\beta=c_N(a_V)$ for the source and target
factors of the pair. Conjugation of the local variable on the source
side corresponds to the adjoint Hecke action.

Normalize the Hecke polynomial in rank $d$ by
$P_d(X)=\sum_i(-X)^i q^{\binom{i}{2}}T_i$ for the unaveraged
double-coset sums. The cosets in $T_i$ are indexed by
$i$-planes $U\subset k_w^d$: one can take a representative
$\gamma_U$ integral with elementary divisors $\varpi_w$ on $i$ axes
and $1$ elsewhere and with reduction kernel $U$.

Then for integral $y$ of residual rank $a$ and width $d$

$$
\sum_{i=0}^{d-a}{d-a\brack i}_q(-Z)^i q^{\binom{i}{2}}
= (Z;q)_{d-a},\qquad (Z;q)_h=\prod_{i=0}^{h-1}(1-q^iZ).
$$
and, given the global equivariance of the theta pairing with this vacuum component and assuming the lift of the constant source form on $U(1)$ is nonzero, this lift has reciprocal Hecke polynomial

$$
(\alpha X;q)_{t_0}\bigl(1-q^{t_0}\alpha\beta^{-1}X\bigr).
$$
If a continuous representation attached to the target has these Hecke polynomials, its normalized trace is $\eta_\ell^{-1}\tau+\sum_{a=0}^{2z-2}\epsilon_\ell^{-a}$ on $G_E$, which identifies semisimplifications.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (Chebotarev [milneANT, Theorem 8.31]):

For a matrix $y$ of width $d$, $y\gamma_U^{-1}$ is integral exactly
when $y$ is integral and $\bar y$ kills $U$. Indeed, in adapted
integral bases the inverse divides the coordinates of $U$ by
$\varpi_w$. If $y\gamma_U^{-1}$ is integral, multiplication by
$\gamma_U$ gives integrality of $y$.

On the target vacuum the transpose coset therefore gives a multiplier
$\alpha^i$ times the indicator of integrality of $y\gamma_U^{-1}$,
where $y$ is the transpose of the local column. On the dual source
vacuum the inverse coset gives the same expression with $y$ the
column and multiplier $\beta^i$. These are the split Weil
change-of-variables formulas: the determinant has valuation $i$,
its unramified splitting-character value is the $i$th power of the
uniformizer value, and the inverse square-root Jacobian contributes
$q^{di/2}$ with $d$ the rank of the opposite space. Thus for integral
$y$ of residual rank $a$ and width $d$, the resulting weighted sum,
with $Z$ incorporating the character and Jacobian, is

$$
\sum_{i=0}^{d-a}{d-a\brack i}_q(-Z)^i q^{\binom{i}{2}}
 = (Z;q)_{d-a},\qquad (Z;q)_h=\prod_{i=0}^{h-1}(1-q^iZ).
$$
Here the Gaussian binomial counts the $i$-planes in $\ker\bar y$;
the finite $q$-binomial identity follows by expanding the product.
For a nonintegral matrix every term vanishes. The column and its
transpose have the same rank $a\in\{0,1\}$. Consequently

$$
(Z;q)_{N-a}=(Z;q)_{t_0}(q^{t_0}Z;q)_{1-a}.
$$
On the target take $Z=\alpha X$. The polynomial argument on the
source is then $q^{t_0}\alpha X/\beta$.

For the global passage, suppose the chosen section of the theta
kernel has this vacuum component at $w$, and that the global lift
pairs the source form and the kernel equivariantly under their finite
translations. In the usual theta integral this equivariance follows
by change of integration variable with invariant measure, provided
the kernel and the chosen section have the specified transformation
law. It moves a target Hecke sum onto the vacuum and then moves the
adjoint source sum onto the source form. The constant source on $U(1)$
has Hecke polynomial $1-X$, since the sole rank-one uniformizer
translation fixes it. Hence its lift has reciprocal Hecke polynomial

$$
(\alpha X;q)_{t_0}\bigl(1-q^{t_0}\alpha\beta^{-1}X\bigr).
$$

Multiplying the global lift by the source level index, as in the
normalization of the manuscript's character lift, preserves this
identity. A nonzero lift is required to read its eigenvalues.

The negative linear coefficient, after the target normalizing twist
by $\alpha^{-1}$ at geometric Frobenius, is
$q^{t_0}/\beta+\sum_{a=0}^{t_0-1}q^a$.
To check the normalization, write $u=\nu\eta$. In even rank the
splitting convention is $a_V=u\,\upsilon_{U(1)}^{z}$, with
$\upsilon_{U(1)}(x/\bar x)=\upsilon(x)^2$. Thus
$\beta=q^{z}u(\varpi_w/\bar\varpi_w)$.
Consequently the first term is $q^{z-1}u(\varpi_w/\bar\varpi_w)^{-1}$,
the uniformizer value of $u(x/\bar x)^{-1}|x|^{1-z}$ in §H.1.
The other terms are the values of $\epsilon_\ell^{-a}$ on geometric
Frobenius. If a continuous representation attached to the target
has these Hecke polynomials, on the density-one set of degree-one
unramified primes of $E$ this gives the normalized trace

$$
\eta^{-1}_{\ell}\tau+\sum_{a=0}^{2z-2}\epsilon_\ell^{-a},
$$
where $\eta_\ell$ is the avatar of $x\mapsto\eta(x/\bar x)$.
Degree-one primes away from ramification are split over $E^+$;
the remaining primes of absolute residue degree at least two have
convergent reciprocal-norm sum. Chebotarev [milneANT, Theorem 8.31] and continuity extend this
trace equality to $G_E$, and characteristic-zero character theory
identifies semisimplifications.

The local computation uses the displayed split action. For its
application to the manuscript's lift one must identify the actual
unramified section and the equivariant global pairing with these
normalizations, and supply the attached target representation.
The integral extension classes and generator-wise clearing operator
require separate first-order congruences. For the higher-rank branch
one also needs ramified label compatibility and the full integral
matrix span for a lattice in the main summand.
