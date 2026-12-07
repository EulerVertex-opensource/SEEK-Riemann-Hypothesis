---
type: proposition
title: "Two-cutoff identity"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 2.1, p. 5"
depends_on: [scaled_cutoff_identity]
uses_definitions: [admissible_datum, signed_excess, smoothed_prime_remainder, legendre_weighted_von_mangoldt]
tags: [part1_analytic]
---
For every [admissible datum](../definitions/admissible_datum.md),

$$
\mathcal T_D=a\left\{B\big[R_{d,q_0}(x)-R_{d,q_0}(x_1)\big]+A R_{d,1}(x_1)\right\}. \tag{2.6}
$$
## Proof

Fix $n$. If $n\equiv1\bmod q_0$, it is a unit modulo $q_1$ and multiplication by $u(-n)$ maps $\Phi_a$ bijectively to the fibre of $-1$. Exactly $B$ images belong to $\Phi_b$. If $n$ is a unit in any other class, the image fibre misses $\Phi_b$. If $n$ is a nonunit, $u(-n)=1$ and $\Phi_a$ is disjoint from $\Phi_b$. Hence the sum over places of $S(a,\tau)$ is

$$
\sum_{n\le a}\left[A\lambda_{d,1}(n)v_{x_1}(n)
+B\lambda_{d,q_0}(n)\big(v_x(n)-v_{x_1}(n)\big)\right].
$$
Apply (2.2) at the two cutoffs. The two copies of $c_{d,q_0}$ cancel. The remaining main terms sum to

$$
a\left[A(\log x_1+c_{d,1})
+\frac{B}{\varphi(q_0)}\log(x/x_1)\right].
$$
This equals $AS_0$ since $\sum_{\tau}\log\kappa(\tau)=f\log(a/x_1)-B\log(x/x_1)$ and $f=A\varphi(q_0)$. Subtracting $AS_0$ gives (2.6).
