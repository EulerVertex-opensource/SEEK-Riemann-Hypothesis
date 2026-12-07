---
type: theorem
title: "One-sided square-root bound at all real cutoffs"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Theorem 4.2, pp. 8-9"
depends_on: [admissible_data_every_scale, one_datum_remainder_bound, centering_and_variation]
uses_definitions: [hypothesis_s, permissible_pair, smoothed_prime_remainder, determinant_bound_d]
tags: [part1_analytic]
---
Assume Hypothesis S. For every $q_0$ divisible by $18480$, $q_0>0$, every prime $d\equiv q_0/2-1\pmod{q_0}$ and every $\varepsilon>0$ there is $Y=Y(q_0,d,\varepsilon)$ such that

$$
R_{d,q_0}(y)\le y^{-1/2+\varepsilon}\qquad(y\ge Y). \tag{4.4}
$$
## Proof

Choose $0<\eta<1/100$ with $7\eta\le\varepsilon$ and an integer
$K\ge24/\eta$. For every sufficiently large integer $x$,
Hypothesis S gives a datum of Theorem 3.1
at $x$ satisfying (D). On this datum (3.1)
gives $m\ge\sqrt{x}$, $L\le2x^\eta$, and $\log x_1\ge x^{\eta/12}$.
For $q=q_0,1$, (4.1) now gives $|R_{d,q}(x_1)|\le x^{-2}$.
Substitution in (2.7) yields

$$
\begin{aligned}R_{d,q_0}(x)&\le64\varphi(q_0)x^{-1/2+6\eta}
+(1+2x^\eta)x^{-2}\\
&\le C x^t,\qquad C=64\varphi(q_0)+3,\quad t=-1/2+6\eta .\end{aligned}
$$
The factor $x^{-1/2}$ comes from $m^{-1}$. For real $y\ge2$ put
$x=\lfloor y\rfloor$. Since $x\ge y/2$ and $-1\le t\le0$, we have
$x^t\le2y^t$, and (4.2) bounds the increment by $26/y$.
Hence for sufficiently large $y$,

$$
R_{d,q_0}(y)\le(2C+26)y^t\le y^{t+\eta}\le y^{-1/2+\varepsilon}.
$$
