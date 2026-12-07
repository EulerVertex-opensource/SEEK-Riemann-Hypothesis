---
type: lemma
title: "Comparing a Selmer group with its dual"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.2, \"Comparing a Selmer group with its dual\", p. 106"
depends_on: []
uses_definitions: [terminal_selmer_datum]
tags: [appendix, appendix_g_selmer]
---
For a terminal Selmer datum and $j\le e$, with $Y=H^1_{\mathcal L^\perp}(E,W^*)$ the dual Selmer group,

$$
\lambda_O Z_{i,j}(J)\leq\lambda_O Y+L_T .
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Source argument (Greenberg–Wiles formula [smith, Theorem 1.8]):

Fix $j\le e$. Define local subgroups $\mathcal L_v\subset H^1(E_v,W)$
as follows. At $v\mid\ell$ use cocycles satisfying the relations of
$Z_v$, modulo coboundaries. At $v\in S$ away from $\ell$ use the image
of $C_v(W)$. At a later auxiliary prime and its conjugate use the
cocycles satisfying the tie, modulo coboundaries. Elsewhere use
unramified classes, including at $w_0,\bar w_0$. The local conditions
contain coboundaries before quotienting: at a later prime inertia acts
trivially, and a nonzero slope requires $\rho(\phi)=1$ on $W$.
Every global class has a unique representative vanishing at $\sigma$,
because $\xi-1$ is invertible. Consequently the normalized tied cocycles
are exactly $H^1_{\mathcal L}(E,W)$. Use the orthogonal complements
$\mathcal L_v^\perp$ for the local Tate pairings to define its dual
$Y=H^1_{\mathcal L^\perp}(E,W^*)$. The finite-module Greenberg--Wiles
formula (A. Smith, Galois cohomology and the Greenberg--Wiles
formula, Theorem 1.8 [smith]) gives

$$
\lambda_O Z_{i,j}(J)-\lambda_O Y
= \sum_{v\text{ finite}}
(\lambda_O\mathcal L_v-\lambda_O H^0(E_v,W))
-r_2(E)\lambda_O W .
$$
Here $H^0(E,W)$ and $H^0(E,W^*)$ vanish since $\sigma$ acts by $\xi$
and $\xi^{-1}$ respectively, the cyclotomic character being trivial at
$\sigma$. Taking logarithms of the cardinality formula to base $|k|$
gives these lengths. At an unramified place the local difference is
zero. At any other finite place, if $D_v$ is the specified local
cocycle group, the difference equals $\lambda_O D_v-\lambda_O W$,
by the exact sequence defining coboundaries. At a tied place a cocycle
is determined by its values on inertia and Frobenius, and the former
value is determined by the latter. Thus $\lambda_O D_v\leq\lambda_O W$.
At a place in $S$ away from $\ell$, the excess costs at most $b_v$.

For $v\mid\ell$ let $r_v=\operatorname{rank} Z_v$.
All scalar coordinate evaluations on $Z_v$ generate a free
submodule of $Z_v^\vee$ of rank at most $r_v$. Each local solution to
the defining linear relations gives a homomorphism from this submodule to
$O/\pi^j$, by sending a coordinate evaluation to the corresponding
coordinate of the solution. Every dependence on the evaluations is a
relation by definition. This map on solutions is injective, so
$\lambda_O D_v\le jr_v$. The stated bound on the sum of ranks offsets the
possible archimedean loss. We obtain

$$
\lambda_O Z_{i,j}(J)\leq\lambda_O Y+L_T .
$$
The choice of $C_v(W)$ at old bad places matters: using all local
cocycles there could enlarge the local error in the definition of $L_T$.
