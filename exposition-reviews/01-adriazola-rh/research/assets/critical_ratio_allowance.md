---
type: lemma
title: "Allowance for the critical ratios"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.2, p. 108"
depends_on: [representation_data_numerical_bound]
uses_definitions: [hypothesis_c_r_arithmetic_twists]
tags: [appendix, appendix_g_selmer]
---
Let $g_0$ be the specified tame generator at the chosen place $w\nmid\ell$ over a level prime, with residue field of size $q_w$. Suppose its Stickelberger character $z=\vartheta(g_0)$ satisfies $z\ne1$, $z^{q_w-1}=1$, its list of Euler exponents has size at most two, and the interpolation identity

$$
v(\psi(\Theta_J))=v(\boldsymbol{1}(\Theta_\varnothing))
+d\,v(\iota(R_\psi)),\qquad d\in\{1,2\},
$$
holds at each character used, where $R_\psi$ is the critical ratio with the stated Euler factors removed. Then, with the simultaneous specialization error $2^{-\ell}$, $dv(\iota(R_\psi))\le4v_\ell(G_0)+2^{-\ell}$. For $1\le n\le r$ and $f\ge1$, both this and the Selmer length estimate fit the common allowance $u_\ell=(4f+3)rv_\ell(G_0)+2^{-\ell}$; in particular the inverse norm of the ratio is at most $\ell^{u_\ell}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For the critical ratios take the specified tame generator $g_0$ at the
chosen $w\nmid\ell$ over a level prime. Suppose its Stickelberger
character $z=\vartheta(g_0)$ satisfies $z\ne1$ and $z^{q_w-1}=1$,
and its list of Euler exponents has size at most two. Then
$(z-1)\mid(q_w-1)$ in the valuation ring: reducing
$0=1+z+\cdots+z^{q_w-2}$ modulo $z-1$ gives the divisibility.
In particular $\beta'-v(\boldsymbol{1}(\Theta_\varnothing))
\le4v_\ell(q_w-1)$. Since the chosen general linear block is over
the field of size $q_w$, $q_w-1\mid G_0$. Assume the interpolation
identity at each character $\psi$ used in the argument is

$$
v(\psi(\Theta_J))=v(\boldsymbol{1}(\Theta_\varnothing))
                        +d\,v(\iota(R_\psi)),\qquad d\in\{1,2\},
$$
where $R_\psi$ is the critical ratio with the stated Euler factors removed.
With the simultaneous specialization error $2^{-\ell}$ this gives
$d\,v(\iota(R_\psi))\le4v_\ell(G_0)+2^{-\ell}$. A negative valuation
already satisfies the required upper bound. For $1\le n\le r$ and $f\ge1$,
both this estimate and the normalized Selmer length estimate give the common
allowance

$$
u_\ell=(4f+3)r v_\ell(G_0)+2^{-\ell}
$$
for all the indicated powers. In particular the inverse norm of the ratio is
at most $\ell^{u_\ell}$. The interpolation identity and the prescribed
inertial and scalar properties are the application-specific inputs in
this deduction.
