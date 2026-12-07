---
type: definition
definition_kind: assumption
title: "Assumption (polynomial existence for twisted Selmer data)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Appendix D.2, pp. 77-78"
depends_on: [hypothesis_c_r_arithmetic_twists, admissible_datum, terminal_selmer_datum, regular_twist_family]
tags: [appendix, appendix_d_finite, hypothesis]
---
Part of hypothesis R (the source: 'the exact point at which the Selmer construction enters'). Start with a CM field $E$, a finite set $S_0$ containing the places
above $\ell$, an inertial element $g_0$ above $S_0$ away from
$\ell$, and finite collections of Selmer data and Stickelberger
systems as in Section 11.2. Normalize module length by
$\operatorname{length}(\mathcal O'/\ell)=1$ for the coefficient
DVR $\mathcal O'$. The numerical allowances of the data and systems
are denoted by $\beta_i$. Assume the coefficient DVR and a torsion level $M_0$ have been chosen together with
$M_0>\beta_i+1$ for every Selmer datum and residue field size
exceeding $2\operatorname{rank}(T_i)
\operatorname{length}_{\rm unscaled}(\mathcal O'/\ell^{M_0})+1$.
The following polynomial existence statement is required.
There is $s_0\ge1$ such that for every rational $u>0$ with
$s_0u<1$, and all sufficiently large $N$, there are

- an auxiliary set $Q$ of at most $s_0/2$ degree-one primes, with
$Q,\bar Q,S_0$ disjoint in the sense that $Q\cup\bar Q$ avoids
$S_0$ and $Q\cap\bar Q=\varnothing$;

- characters $\lambda_a$ of $\operatorname{Gal}(\bar E/E)$
with values in $\mathbb Z/\ell^N$, induced by
$z\mapsto z/\bar z$ from tame characters of level $a$, trivial
above $\ell$, and surjective on inertia at $a$;

- integral polynomials $P_i$ and points $x_i$ on these
variables with coordinates of valuation at least $u$ and
$v(P_i(x_i))\le\beta_i+s_0u$.

For $\zeta_a^{\ell^N}=1$, put
$\psi=\prod_{a\in Q}\zeta_a^{\lambda_a}$.
For each system, $P_i((\zeta_a-1)_a)$ is its twisted
group-ring evaluation at $\psi$. For each datum with this evaluation
of valuation $<\beta_i+1$, that valuation bounds the normalized
length of its divisible-coefficient Selmer group twisted by $\psi$.
Sections G.1 and G.2 give a polynomial construction for abstract Selmer and Stickelberger data, with precise hypotheses on the local conditions, scalar inertia and Euler factors. Application to the critical pairs requires those hypotheses for their actual representations and values.

*Notation:* $\ell$ is the fixed prime and $\mathcal O'$ the coefficient discrete valuation ring over $\mathbb Z_\ell$; a Selmer datum is a lattice $T_i=\mathcal O'^{n_i}$ with continuous Galois action and local conditions as in the terminal Selmer datum, with numerical allowance $\beta_i$; a Stickelberger system is an integral group-ring element $\Theta=\sum_bc_b[b]$ over a ray class group, evaluated at a character $\psi$ by $\psi(\Theta)=\sum_bc_b\psi(b)$ (equivalently, its polynomial $P_J(X)=\sum_bc_b\prod_j(1+X_j)^{h_j(b)}$ at $X_j=\zeta_j-1$; Appendix G.1). Here $N$ is the twist level ($\ell^N$-torsion characters), not the auxiliary prime $N$ of the [admissible datum](./admissible_datum.md).
