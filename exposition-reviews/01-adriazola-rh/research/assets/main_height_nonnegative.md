---
type: lemma
title: "Sign of the common height"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 12, eq. (12.1), p. 54"
depends_on: []
uses_definitions: [main_height, admissible_datum, signed_excess]
tags: [part2_determinant]
---
For every [admissible datum](../definitions/admissible_datum.md), the main height satisfies $H\ge0$, and $U>0$, $V>0$. Moreover $0\le S(y,\tau)\le 4y\log x_1\le yL$ for $0\le y\le a$, and $j(y)\ge19yL$ for integers $0\le y\le a$.

## Proof

For $0\le y\le a$, the summand in $S(y,\tau)$ vanishes for $\nu>x_1$,
since $\kappa\ge a/x_1$. Every other term is bounded above by
$2y\Lambda(\nu)/\nu$. For every positive integer $h$,
$h/\nu\le2\lfloor h/\nu\rfloor$ when $\nu\le h$. Consequently

$$
\sum_{\nu\le h}\frac{\Lambda(\nu)}{\nu}
\le\frac{2}{h}\sum_{\nu\le h}\Lambda(\nu)\lfloor h/\nu\rfloor
=\frac{2}{h}\log(h!)\le 2\log h.
$$
The equality counts the prime-power divisors of each integer up to $h$.
Thus $0\le S(y,\tau)\le4y\log x_1\le yL$.
Here is a direct lower bound on the archimedean term which suffices for
the cancellation. From $\mathrm{rd}_E\ge1$,
$\log\Omega\le\log(2\pi)+|c_K|\le 2+C_P\le L$ by the first scale
inequality. Since $M\ge b^{20}$, $\log(M/\Omega)\ge19L$.
For an integer $0\le y\le a$, $j(y)\ge19yL$.
Apply this with $y=\kappa(\tau)$ and sum (8.1).
Both $m$ and $k$ are positive by the rank and scale bounds. In particular,

$$
H\ge0,\qquad U>0,\quad V>0 . \tag{12.1}
$$
This proof needs no estimate on the sign of $\mathcal T_D$.
