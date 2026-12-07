---
type: lemma
title: "Centering and variation of the smoothed remainder"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma 4.1, p. 8"
depends_on: [dirichlet_series_of_weighted_primes]
uses_definitions: [smoothed_prime_remainder, legendre_weighted_von_mangoldt, regularized_log_derivative_average]
tags: [part1_analytic]
---
Fix an odd prime $d$ and a positive integer $q$ coprime to $d$.
For every integer $K\ge1$ and all sufficiently large $y$,

$$
|R_{d,q}(y)|\le (\log y)^{-K}. \tag{4.1}
$$
For all $1\le u\le v$ one has

$$
|R_{d,q}(v)-R_{d,q}(u)|\le 13(v-u)/u. \tag{4.2}
$$
## Proof

Write $A_{d,q}(t)=\sum_{n\le t}\lambda_{d,q}(n)$ and $e(t)=A_{d,q}(t)-t/\varphi(q)$.
Integrating the step function gives

$$
R_{d,q}(y)=\int_1^y\frac{e(t)}{t^2}\,dt-c_{d,q}. \tag{4.3}
$$
Each $n\le y$ contributes $\lambda_{d,q}(n)\int_n^y t^{-2}\,dt$.
By $0\le\lambda_{d,q}\le2\Lambda$ and Chebyshev's bound
$\sum_{n\le t}\Lambda(n)\le6t$, we have $|e(t)|\le13t$.
Integration over $[u,v]$ gives (4.2).

For (4.1), apply the prime number theorem in progressions modulo
the fixed integer $qd$ [MV, Corollary 11.19]. On the reduced classes congruent to $1\bmod q$,
the weights $1-\chi_d$ sum to $\varphi(d)$ by the Chinese remainder
theorem. Among nonunits modulo $qd$, only powers of $d$ can contribute,
with total weight $O_d(\log(2t))$. Thus for each fixed $B>1$,

$$
A_{d,q}(t)=\frac{t}{\varphi(q)}+O_{q,d,B}\big(t/(\log t)^B\big)\qquad(t\ge2).
$$
Hence $e(t)t^{-2}$ is integrable at infinity. For real $s>1$, partial
summation and (2.4) give

$$
s\int_1^\infty e(t)t^{-s-1}\,dt
=\sum_{n\ge1}\lambda_{d,q}(n)n^{-s}-\frac{s}{\varphi(q)(s-1)}
=G_{d,q}(s).
$$
Letting $s\downarrow1$ by dominated convergence gives
$\int_1^\infty e(t)t^{-2}\,dt=G_{d,q}(1)=c_{d,q}$. Thus $R_{d,q}(y)$
is the negative of the tail integral. With $B=K+2$ this is
$O_{q,d,K}((\log y)^{-K-1})$, giving (4.1) with coefficient one
for sufficiently large $y$.
