---
type: proposition
title: "Strength of the determinant criterion"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Corollary 7.2, pp. 13-14"
depends_on: [analytic_implication_grh, centering_and_variation, two_cutoff_identity, admissible_data_every_scale]
uses_definitions: [hypothesis_s, determinant_bound_d, signed_excess, admissible_datum, smoothed_prime_remainder]
tags: [part1_analytic]
---
Hypothesis S is equivalent to GRH for Dirichlet $L$-functions.
Under GRH, for fixed permissible $(q_0,d)$ and fixed $0<\eta<1/100$,
every [admissible datum](../definitions/admissible_datum.md) at the scales of (3.1) satisfies
$m|\mathcal T_D|\le fa(\log b)^5$ at every sufficiently large integer $x$.

## Proof

Theorem 1.1 gives the forward implication.
Assume GRH and take $Q=1$ or $Q=q_0$. Write
$\psi(t,\xi)=\sum_{n\le t}\Lambda(n)\xi(n)$. Orthogonality gives

$$
A_{d,Q}(t)=\frac1{\varphi(Q)}
\sum_{\xi\bmod Q}\bigl(\psi(t,\xi)-\psi(t,\xi\chi_d)\bigr).
$$
There is one principal character in the first sum. Every twist in the
second sum is nonprincipal by the Chinese remainder theorem, including
when $Q=1$. The prime number theorem under GRH at the fixed levels
$Q,Qd$ gives $A_{d,Q}(t)-t/\varphi(Q)\ll_{d,Q}\sqrt{t}\log^2(2t)$
[MV, Theorem 13.7]. Imprimitive Euler factors change the corresponding
primitive sums by $O_{d,Q}(\log(2t))$.
By (4.3) and Lemma 4.1, $R_{d,Q}(y)$ equals
the negative tail integral of this centered error against $dt/t^2$.
Thus $\lvert R_{d,Q}(y)\rvert\ll_{d,Q} y^{-1/2}\log^2(2y)$.

The fibre of $-1\bmod q_0$ has $A$ members, so its selected subset has $B\le A$. Substitution in (2.6), with $f=A\varphi(q_0)$ and $m<2\sqrt{x}$, gives

$$
\frac{m|\mathcal T_D|}{fa}\ll_{d,q_0}\log^2(2x)
+\sqrt{x/x_1}\log^2(2x_1)=o(L^5).
$$
Indeed $x_1=\lfloor\exp(x^{\eta/6})\rfloor$ makes the second term tend
to zero, and $L>x^\eta$. The estimate is uniform over the data at the
fixed parameters. Theorem 3.1 supplies a datum at each
sufficiently large integer $x$, proving Hypothesis S.
