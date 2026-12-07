---
type: lemma
title: "Finite gains and the identity for the size"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.3, eq. (9.5), pp. 20-21"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height, signed_excess, legendre_weighted_von_mangoldt]
tags: [part2_determinant, section9_short_forms]
---
Let $\mathcal P$ be the primes $p<x_1$ nonsplit in $\mathbb Q(\sqrt{-d})$. For an inert $p$ take $I_p$ to be the positive odd exponents and $v_p=1$. For the ramified prime take all positive exponents and $v_d=1/2$. At a split prime set $s_p=0$. Put

$$
\begin{aligned}s_p(y,\tau)&=v_p\sum_{e\in I_p}(y/p^e-\kappa(u(-p^e)\tau))_+,\\
\gamma_p&=m\left[\sum_{\tau\in\Phi_a}s_p(a,\tau)
+k\sum_{\tau\in\Phi}s_p(\kappa(\tau),\tau)\right],
& \mathfrak g&=\sum_{p\in\mathcal P}\gamma_p\log p .\end{aligned}
$$
Then only finitely many summands are positive, $\gamma_p=0$ for $p\ge x_1$, and

$$
H-m\mathcal T_D+2\mathfrak g=mA S_0+mk\sum_{\tau\in\Phi}j(\kappa(\tau)). \tag{9.5}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Only finitely many summands are positive. For an inert prime $1-\chi_d(p^e)$ equals two at odd exponents and zero at even ones. For $p=d$ it equals one. Thus regrouping $\Lambda(n)(1-\chi_d(n))$ by prime powers gives

$$
2\mathfrak g=m\sum_{\tau\in\Phi_a} S(a,\tau)+mk\sum_{\tau\in\Phi}S(\kappa(\tau),\tau).
$$
Here $\gamma_p$ vanishes for $p\ge x_1$, since $y\le a$ and $\kappa\ge a/x_1$. Substituting (8.1) yields the identity *[the display that follows in the source is the one stated above]*
