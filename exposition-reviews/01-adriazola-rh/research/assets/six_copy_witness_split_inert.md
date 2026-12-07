---
type: lemma
title: "Six-copy witness in every residual degree (split and inert primes)"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.6, eq. (A.1), p. 65"
depends_on: [cm_curve_normal_form]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
For these two cases set $\pi=p$ and let $q=p$ at a split prime and
$q=p^2$ at an inert prime. Take $\rho=1/(q-1)$ and
$\gamma=1/(p-1)-\rho$. Use the same one-curve identities as above,
with the following meaning for the endomorphism identity:
$T\in\mathcal O[[y]]$, $T=z+O(z^2)$, and

$$
T(pz)=pT(z)+b_1T(z)^q+
\sum_{i\ge2}b_iT(z)^{1+i(q-1)},\qquad
b_i\in\mathcal O,\quad v(b_1)=0.
$$
For split $p$, this is the height-one CM parameter input, including at
$p=2$. The unscaled ring $\mathcal O[[y]]$ consists of integral
series in the local curve coordinate; its elements need not have integral
coefficients when expanded in the additive variable $z$.

Then each multidegree $\nu$ has a six-copy witness of valuation at most

$$
\gamma|\nu|-V(\nu),\qquad V(\nu)=\sum_\tau v(\nu_\tau!). \tag{A.1}
$$
At a split prime $\gamma=S_p=0$, which proves the twelve-copy bound there.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

**Six copies in every residual degree.**
Choose $\varpi^{q-1}=-p/b_1$. The same coefficient induction as in
Appendix A.1 makes $Y=T(\varpi z)/\varpi$ integral and gives
$Y-Y^q\equiv z\pmod p$. Indeed after division by $p\varpi$ the higher
terms of the endomorphism acquire factors
$\varpi^{i(q-1)}/p\in p\mathcal O$, and the recursion at degree $m>1$
divides by the unit $1-p^{m-1}$. Reduction yields
$[z^{q^j}]Y\equiv1\pmod p$.
At $N=q^j$, Legendre's formula again gives $v(N!)=(N-1)/(p-1)$.
It follows exactly as above that each multidegree $\nu$ has a six-copy
witness of valuation at most

$$
 \gamma|\nu|-V(\nu),\qquad V(\nu)=\sum_\tau v(\nu_\tau!).
$$

Here one uses the integral addition law, the six-theta product identity
and a form with all coefficients units. At a split prime $\gamma=0$
and $S_p=0$. Taking six more constant terms proves the entire split case.
