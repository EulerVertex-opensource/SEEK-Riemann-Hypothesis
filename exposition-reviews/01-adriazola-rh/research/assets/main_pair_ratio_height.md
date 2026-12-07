---
type: lemma
title: "Height of the main critical ratios"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, eqs. (11.8)-(11.9), pp. 47-48"
depends_on: [untwisted_rank_one_norm_height, sharp_test_form_estimate, regular_twist_existence, height_predicate_calculus]
uses_definitions: [admissible_datum, datum_spaces_and_maps, height_predicate, regular_twist_family, hypothesis_c_f_rank_one_values]
tags: [part2_determinant, section11_lower_determinant]
---
For a main critical pair $p$ of lift $j$ and the regular twist $\eta_\iota$,

$$
\operatorname{ht}(R_p(\eta_\iota^j)^{-1})
\le 6B_0-A_0 . \tag{11.9}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Now take $\vartheta=\eta_\iota^j$, $\phi=\phi_\vartheta$,
$\rho=R_{q_2}(\vartheta)$ and choose another test form
$\Xi'$ at $\bar\iota$ for the same $\vartheta$.
Since $\rho$ is real, multiplying the two inequalities gives

$$
|\langle\Xi,\phi\rangle\langle\phi,\Xi'\rangle|_\iota
\ge |c_0\bar c_0\rho^2|_\iota\ell^{-2s_\ell}.
$$
Denote the nonzero pairing product by $I_\iota$. Direct projection
onto the line gives
$\langle P_\phi\Xi,P_\phi\Xi'\rangle=I_\iota/\|\phi\|^2$.
By the rank-one norm formula for the Hecke ratio,

$$
\begin{aligned}R_p(\vartheta)^{-1}
&=N_\eta^{2z-1}\frac{\|\phi_1\|^2}{\|\phi\|^2}\\
&=N_\eta^{2z-1}\|\phi_1\|^2
\langle P_\phi\Xi,P_\phi\Xi'\rangle\rho^{-2}
\frac{\rho^2}{I_\iota}.\end{aligned} \tag{11.8}
$$
The first factor after the modulus power costs $B_0-J_0$ by
(11.6); the projection costs $B_0$ by regularity;
the ramified ratio costs $2x_1$. For the last factor use multiplier
$c_0\bar c_0$, archimedean budget $2B_0$ and finite budgets
$2s_\ell$; equivalently the local norm bound is
$\ell^{2s_\ell}$. It costs at most $2B_0+S_{\Sigma}$.
Since $x_1\le B_0$ and the modulus power costs nothing, *[the display that follows in the source is the one stated above]*
