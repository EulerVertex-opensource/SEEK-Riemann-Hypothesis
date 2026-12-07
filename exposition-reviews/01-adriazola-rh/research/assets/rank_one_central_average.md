---
type: lemma
title: "The central average for the rank-one line"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix D.3, pp. 77-78"
depends_on: []
uses_definitions: [admissible_datum, hypothesis_c_r_arithmetic_twists]
tags: [appendix, appendix_d_finite]
---
Let $\phi$ be the lift of the constant source form for one rank-one lift datum, $P=P_{\mathbb C\phi}$, and $N_0$ the number of chosen-level classes on $U(1)$. With $S=\sum_cT(s_c)$, for every test form $\Xi'$ the form $S^*\Xi'$ is integral at $\iota$ and orthogonal to the false lifts lying in $(\mathbb C\phi)^\perp$ (so the clearing operator on $\mathbb C\phi$ applies to it), and $PS^*\Xi'=N_0P\Xi'$. Consequently, if the rank-one clearing estimate with exponent $\gamma$ holds, then for test forms $\Xi,\Xi'$

$$
|\iota\langle P\Xi,P\Xi'\rangle|
\le e^\gamma\,|\iota N_0|^{-1}
=\exp\bigl(\gamma+v_\ell(N_0)\log\ell\bigr).
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (uses the Weil representation's scalar action [weil]):

Fix one rank-one lift datum and let $\phi$ be the lift of the
constant source form. Put $P=P_{\mathbb C\phi}$; the case
$\phi=0$ is immediate. The test-form condition says that a form is
integral at every place above $\ell$ and orthogonal to the false
lifts lying in the kernel of the normalized descent. The clearing
operator on $\mathbb C\phi$ applies to forms orthogonal to false
lifts lying in $(\mathbb C\phi)^\perp$. These conditions are
connected by a class sum.

Let $s_c$ run over representatives of the $N_0$ chosen-level
classes on $U(1)$, integral above $\ell$. To arrange integrality,
write a representative as $a/\bar a$ as below and use weak
approximation in $E$ to make $a$ a unit at all places above
$\ell$ by multiplication by a rational idele from $E^\times$.
Let $T(z)$ be central translation on the target multiplied by
the unitary descent character at $z$; $T(z)^*=T(z^{-1})$.
For the lift kernel $K(g)$ the central action is
$T(z^{-1})K(g)=K(gz)$. This uses the diagonal scalar action in the
Weil representation (see [weil] for the representation): its character on the defining block is the
inverse of the factor multiplying the translation. We use here the
specified Weil model and its scalar action. Since the stabilizers
are trivial, $\phi=\sum_c K(s_c)$, and translating all representatives
permutes the classes. Thus $T(z)\phi=\phi$ and, for every $g$,
$\sum_c T(s_c^{-1})K(g)=\phi$.

Write $S=\sum_c T(s_c)$. If $z\perp\phi$, the descent of
$Sz$ vanishes: its value at $g$ is
$\langle K(g),Sz\rangle=\langle\phi,z\rangle=0$, with the
usual kernel realization of the normalized descent. Central
translations commute with each finite Hecke operator and with the
residue-type idempotent because both are sums of translations.
Thus $S$ carries a false lift in $(\mathbb C\phi)^\perp$
at a fixed place into a false lift in the descent kernel at the same
place. If $\Xi'$ is a test form, $S^*\Xi'$ is therefore
orthogonal to the former false lifts. It is also integral at
$\iota$: the representatives and their inverses are integral
above $\ell$, so scalar translation preserves the local Weyl
lattice, and the normalizing character is an $\ell$-adic
unit there (the finite-order part is a root of unity and the
algebraic-weight factors are local units).
Finally $PS^*\Xi'=N_0P\Xi'$, since $S\phi=N_0\phi$.

Suppose the rank-one clearing estimate with exponent $\gamma$
has been established. Its operator on the line is a scalar $\mu$
with $|\iota\mu|\ge e^{-\gamma}$; its pairing clause gives
$|\iota\langle \Xi,\mu P S^*\Xi'\rangle|\le1$ for any form
$\Xi$ integral at all places above $\ell$.
Since $\langle P\Xi,P\Xi'\rangle=\langle\Xi,P\Xi'\rangle$,

$$
|\iota\langle P\Xi,P\Xi'\rangle|
 \le e^\gamma\,|\iota N_0|^{-1}
 =\exp\bigl(\gamma+v_\ell(N_0)\log\ell\bigr).
$$
Only one clearing scalar occurs. Applying the two projections
separately would lose this coefficient.
