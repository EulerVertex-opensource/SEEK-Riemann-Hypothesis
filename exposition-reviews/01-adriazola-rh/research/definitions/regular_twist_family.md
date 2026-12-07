---
type: definition
title: "Definition (regular family of finite-place twists)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 11.2, p. 43"
depends_on: [admissible_datum, datum_spaces_and_maps, m_fold_twist_and_integrality, height_predicate, main_height, theta_tower_spaces]
tags: [part2_determinant, section11_lower_determinant]
---
Let $W$ be the good subspace on $Y_0$ introduced in
§8. The archimedean factor at $Y_0$
is the prescribed discrete-series type. The algebraic Weyl-valued
model used to measure a lifted vector is on the definite space $Y_m$.
We use the common $H,U,V,L$ and write

$$
B_0=U/(mk),\qquad
A_0=\sum_{\tau\in\Phi}
\bigl(j(\kappa_\tau)-
S(\kappa_\tau,\tau)\bigr),\qquad H=mk A_0.
$$

With $j$ and $S$ as in (8.1),
$k=r+1-m$, and the difference of ranks in a single lift is
$\delta=5r$. The lift of the ordered family will always be the full
chain $\Theta_\eta$. For an $m$-fold twist $\eta$, set
$N_\eta=\prod_{w\in Q(\eta)}q_w$, so $N_1=1$. At a prime $\ell$
the allowed twists satisfy $(\ell,N_\eta)=1$.

We need a single $m$-fold twist $\eta_\iota$ for each local
identification, simultaneously good for all $m$ single lifts, not
one twist for each member of $y$ or one for each $j$. No relation
between $\eta_\iota$ and $\eta_{\bar\iota}$ is required.
A critical pair $p=(\nu,z)$ is a unitary character with its negative
archimedean weight and tame part, and an integer $z$ in the critical
range specified by $D$; write

$$
R_p(\vartheta,s)=
\frac{|L^{S}(z,(\nu\vartheta^s)^{-1})|}
{|L^{S}(z,\nu^{-1})|},\qquad s=\pm1,
$$

where in the denominator $S$ comprises the chosen places and their
conjugates, and in the numerator it additionally comprises $Q(\vartheta)$
and its conjugates. The change of omitted factors is included in the
explicit modulus powers below. For $s=1$ omit $s$.
The positive ratios are viewed as complex scalars, so their
conjugates need not have the same size. A ramified pair has tame part
nontrivial exactly at the chosen places. Let $J_j(\eta)=\eta^j$,
and use the superscript $j$ only for the power of the twist.

The required regularity is as follows:

- $(N_{\eta_\iota},\ell)=1$;

- for each ramified $p$, each $j$ and sign $s$,
$\operatorname{ht}(R_p(\eta_\iota^j,s)^{-1})\le x_1$;

- for each $j$ there is a nonnegative logarithmic local budget
$\beta_{j,\ell}$ with $\sum_{\ell\in F}\beta_{j,\ell}\le B_0$.
Write $E_{j,\vartheta}$ for the image of the single lift on good
forms on $W_j$ and $P_{j,\vartheta}$ for its orthogonal projection.
There is an operator $\Lambda_\iota$ on $E_{j,\eta_\iota^j}$
with $|\det\Lambda_\iota|_\iota\ge
\exp(-d_T r\beta_{j,\ell})$ such that
$\Lambda_\iota P_{j,\eta_\iota^j}$ takes integral forms
orthogonal to false lifts to integral forms there. Also, for each
main critical pair $p$ of lift $j$, if $\Xi,\Xi'$ are test forms
for its character lift $\phi_\iota$ (integral for every embedding into $\mathbb C_\ell$ and
orthogonal to false lifts in the kernel of the adjoint), then

$$
|\langle P_{\phi_\iota}\Xi,P_{\phi_\iota}\Xi'\rangle|_\iota
\le e^{\beta_{j,\ell}}.
$$

Here $P_\phi$ is projection onto $\mathbb C\phi$.

*Notation from Section 11.3 of the source:* for $1\le j\le m$, the single lift of stage $j$ with twist $\vartheta$ is the stage-$j$ theta lift $T_\vartheta$ restricted to the good forms of $W_j$; these source spaces have dimension $d_T$ (by the identity case of the trace comparison of Appendix C). $Q(\eta)$ is the auxiliary support of the $m$-fold twist $\eta$ and $q_w$ the residue norm at $w$; $\iota$ is an identification $\mathbb C\simeq\overline{\mathbb Q}_\ell$ and $F$ any finite set of primes, as for the height predicate. The chosen places, the critical range specified by $D$, false lifts, main critical pairs of lift $j$, the character lift $\phi_\iota$ and test forms are fixed in the source only by reference to the construction.
