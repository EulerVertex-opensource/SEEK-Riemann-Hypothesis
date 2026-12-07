---
type: definition
title: "Definition (signed excess of an admissible datum)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 2.2, eq. (2.5), p. 5; Section 8, eq. (8.1), p. 15"
depends_on: [admissible_datum, legendre_weighted_von_mangoldt, smoothed_prime_remainder]
tags: [part1_analytic, part2_determinant]
---
Let $D$ be an [admissible datum](./admissible_datum.md), with places $\Phi$, fibre $\Phi_a$, weights $\kappa$, and $a=xb$. With $x\le x_1\le a=xb$, the weight $\kappa(\tau)$ equals $b=a/x$ on $\Phi_b$ and $a/x_1$ elsewhere. For an integer $t$ let $u(t)$ be its class if it is a unit modulo $q_1$, and the identity of $\Phi$ otherwise. For $0\le y\le a$ put

$$
\begin{aligned}S(y,\tau)&=\sum_{n\le a}\lambda_{d,1}(n)
\big(y/n-\kappa(u(-n)\tau)\big)_+,\\
S_0&=a\left(\log a-\frac1f\sum_{\tau\in\Phi}\log\kappa(\tau)+c_{d,1}\right),
&\mathcal T_D&=\sum_{\tau\in\Phi_a}\big(S(a,\tau)-S_0\big).\end{aligned} \tag{2.5}
$$
