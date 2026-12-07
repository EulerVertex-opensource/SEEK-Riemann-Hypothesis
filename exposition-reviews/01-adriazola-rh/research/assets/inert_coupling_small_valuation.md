---
type: lemma
title: "An inert coupling yields a small valuation"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.3, pp. 60-61"
depends_on: [inert_normal_form_unit, multivariate_vacuum_normal_form]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
Let $p>2$ be inert and take selected starts $\tau\in\Phi_0$ with odd exponents $e_\tau$.
Require the following uniqueness property. Among pairs $(\sigma,a)$ with
$\sigma\in\Phi_0$, $a$ odd, $a\le e_\tau$ and $\sigma_a=\tau_{e_\tau}$, the only pair is $(\tau,e_\tau)$. Take $j_\tau$ copies of this pairing,
put $J_0=\sum j_\tau$, and write $\nu',\nu''$ for the degrees of its powered and unpowered variables. Thus $|\nu''|=J_0$ and $|\nu'|=\sum p^{e_\tau}j_\tau$.
Use the normal form $F(z)=\Theta(\varpi z)=W\exp(s_0\Omega)$ of the unmodified frame theta product. Here $W(0)=1$ and $v(s_0)=1/(p-1)-1<0$.

Assume the CM product identity for six integral scalars $\delta_c$ with $\delta_0=1$, $\sum\delta_c^2=0$ (which exist). Then the six-copy product has a coefficient of valuation at most $-J_0$ and at most $\gamma|\nu'+\nu''|-J_0-v(\nu'!)-v(\nu''!)$; precisely,

$$
v\big([z'^{\nu'}z''^{\nu''}]G\big)
=J_0 v(s_0)-v(\nu''!),\qquad
v(\nu''!)=\sum_\tau v(\nu''_\tau!).
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

There are six integral scalars $\delta_c$ with $\delta_0=1$ and
$\sum\delta_c^2=0$. Indeed any sequence of positive integers tending to $-1$ in $\mathbb Z_p$ can be represented by four integer squares. Compactness in $\mathbb Z_p^4$ yields four squares representing $-1$ in the limit. Append $1$ and $0$. We use the CM product identity that $\prod_c\theta(\delta_c z)$ belongs to the integral curve series ring under this square-sum condition. Its constant term is one. Substitution of the frame forms, multiplication with multiplicities and rescaling show that $U(z)=\prod_c F(\delta_c z)$ has integral coefficients and constant term one. Introduce independent variable blocks $z',z''$ and form

$$
G=F(z'+z'')\prod_{c\ne0}F(\delta_c z').
$$
Only the first factor depends on $z''$. When differentiating $g_0G$ in an end variable $z''_{\tau_{e_\tau}}$, with $g_0$ integral, divide the result by $s_0G$. The new integral factor reduces to $g_0\,\partial_{\tau_{e_\tau}}\Omega(z'+z'')$ in the residue field: the derivative of $g_0$ and the logarithmic derivative of $W$ both carry $s_0^{-1}$ of positive valuation. Iterating $J_0$ times and then putting $z''=0$ gives $s_0^{J_0}gU$, where modulo the maximal ideal $g$ is the product of these first derivatives with the prescribed multiplicities.

Set the variables outside $\Phi_0$ to zero. In residue characteristic $p$, differentiating $\Gamma_a^{p^j}$ kills the terms with $j>0$ and differentiating the powered side of $\Gamma_a$ gives zero for $a$ odd. The derivative at an end has unique monomial of lowest total degree
$\lambda_{e_\tau,0}z_\tau^{p^{e_\tau}}$ by the uniqueness assumption.
These coefficients are units by the inert calculation above. Thus the coefficient of $z'^{\nu'}$ in $gU$ is a unit. Terms discarded by restricting to $\Phi_0$ cannot contribute to this multi-index. It follows that

$$
v\big([z'^{\nu'}z''^{\nu''}]G\big)
 =J_0 v(s_0)-v(\nu''!),\qquad
 v(\nu''!)=\sum_\tau v(\nu''_\tau!).
$$
Reversing the initial $\varpi$-scaling subtracts $\rho|\nu'+\nu''|$ from the valuation. The substitutions were integral, so the ultrametric inequality provides a coefficient of the original six-copy product with at most that valuation. In particular the valuation is at most $-J_0$ since
$|\nu'+\nu''|\ge(p+1)J_0$ and $\rho(p+1)=1/(p-1)$.
It is also at most
$\gamma|\nu'+\nu''|-J_0-v(\nu'!)-v(\nu''!)$ by
$v(\nu'!)\le |\nu'|/(p-1)$.
