---
type: proposition
title: "The Taylor witness at the ramified prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.5, pp. 63-65"
depends_on: [ramified_one_variable_derivatives, integral_frame_with_unit_row, admissible_data_every_scale]
uses_definitions: [admissible_datum, permissible_pair]
tags: [appendix, appendix_a_jets]
---
Under the local curve data at $p=d$ and the frame with a unit row, for every multidegree $\ell$ with $\kappa_\tau\le\ell_\tau\le\kappa_\tau+x^{42}$ there are twelve coefficients (six copies of $H_i\Theta$ and six constant terms) whose valuation sum is at most

$$
S_p+\sum_\tau v(B_\tau)-\sum_\tau v(\ell_\tau!),
$$
for all sufficiently large $x$ at fixed permissible parameters and scale exponent.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

**Recovering a multidegree.**
Let $L_j(z)$ be the frame's local linear forms, with
$L_*(z)=\sum_\tau u_\tau z_\tau$ one member such that $v(u_\tau)=0$
for all $\tau$. Write $\Theta=\prod_j\theta(L_j)^{c_j}$, and
$\mathcal A$ for the image of the integral formal power series ring
under substitution of the $y(L_j)$. Choose six $p$-adic integers
$\delta_0=1,\ldots,\delta_5$ with $\sum\delta_i^2=0$ as in Appendix A.3.
Then $U(z)=\prod_{i=0}^5\Theta(\delta_i z)$ belongs to $\mathcal A$ and
has constant term one. Taking the formal inverse in the generator
variables gives $U^{-1}\in\mathcal A$.
For a multidegree $\ell$, set $n=|\ell|$ and choose $g$ as above.
The coefficient of $z^\ell$ in $g(L_*)$ is

$$
g^{(n)}(0)\prod_\tau u_\tau^{\ell_\tau}/\prod_\tau\ell_\tau!.
$$
Its valuation is at most $\gamma n-\sum_\tau v(\ell_\tau!)$.
Take $H_0=g(L_*)U^{-1}$ and $H_i=1$ for $1\le i\le5$. Then
$\prod_i(H_i\Theta)(\delta_i z)=g(L_*(z))$.
Its indicated coefficient is a finite sum over
$\alpha_0+\cdots+\alpha_5=\ell$. The factors
$\delta_i^{|\alpha_i|}$ have nonnegative valuation when nonzero.
Consequently at least one product of coefficients of the six unscaled
series has valuation at most $\gamma n-\sum_\tau v(\ell_\tau!)$.
Six further copies contribute their constant terms one.

**Comparison with the ramified prime sum.**
Fix the [permissible pair](../definitions/permissible_pair.md) and the scale exponent of Theorem 3.1; all estimates
below hold for all sufficiently large integer $x$ at those fixed parameters.
Write $w=a/x_1$, $h=\lceil 6b/k\rceil$ and
$B_\tau=\prod_{i=1}^h((\ell_\tau-h)_++i)$.
The square of $d\equiv q_0/2-1\pmod{q_0}$ is one modulo $q_0$,
and neither $1$ nor $q_0/2-1$ equals $-1$ modulo $q_0$.
Thus no $e\ge1$ has $-p^e\equiv1\pmod{q_0}$.
In particular $\tau$ and $-p^e\tau$ cannot both have weight $b$,
since all such places lie over $-1$. The formula for $S_p$ gives exactly

$$
\gamma\sum_\tau\kappa_\tau-S_p
=\tfrac12\sum_\tau\sum_{e\ge1}
\min(\kappa_\tau p^{-e},\kappa_{-p^e\tau}).
$$
Every summand of the inner sum is at most $w$ and at most $bp^{-e}$.
Set $N=1+\lceil\log_p k\rceil$. Splitting the inner sum at $N$ bounds it
by $Nw+2b/(kp)$. The scale relations give
$Nw=o(b/(kp))$ since $N k p x/x_1\to0$. Also
$x^{42}=o(b/(kp))$ since $k=O(x^5)$ and $\log b>x^\eta$
for a fixed $\eta>0$.
For $\kappa_\tau\le\ell_\tau\le\kappa_\tau+x^{42}$ it follows that

$$
\gamma |\ell|-S_p\le f\left(\gamma x^{42}+Nw/2+b/(kp)\right)
\le f\big\lfloor h/p\big\rfloor
\le\sum_\tau v(B_\tau).
$$
Indeed $h/p\ge6b/(kp)\to\infty$ and every interval of $h$
consecutive integers contains at least $\lfloor h/p\rfloor$ multiples of $p$.
The twelve coefficients just obtained therefore have valuation sum at most

$$
S_p+\sum_\tau v(B_\tau)-\sum_\tau v(\ell_\tau!).
$$
This gives the required ramified witness with one copy of the loss budget
instead of two. The assumptions used are the stated local CM identities
and the existence of the frame with a unit row. Realizing these coefficient
products by integral adelic test forms is a separate step.
