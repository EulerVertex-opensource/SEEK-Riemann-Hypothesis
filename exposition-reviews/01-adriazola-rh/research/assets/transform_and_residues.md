---
type: proposition
title: "Laplace transform of the remainder and its residues"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 5.1, p. 9"
depends_on: [dirichlet_series_of_weighted_primes]
uses_definitions: [smoothed_prime_remainder, regularized_log_derivative_average]
tags: [part1_analytic]
---
Let $d$ be an odd prime coprime to $Q$.
Put $E(v)=R_{d,Q}(e^v)$ and initially, for $\Re s>2$, set

$$
F(s)=\int_0^\infty E(v)e^{(1-s)v}\,dv.
$$
Then

$$
F(s)=\frac{G_{d,Q}(s)/s-c_{d,Q}}{s-1}. \tag{5.1}
$$
Its meromorphic continuation has at most simple poles in $\Re s>0$ and is regular at $1$. Write

$$
n_Q(z)=\sum_{\eta\bmod Q}\operatorname{ord}_z D_\eta,
\qquad n_{Q,d}(z)=\sum_{\eta\bmod Q}\operatorname{ord}_z D_{\eta\chi_d}.
$$
With residue zero at regular points, for $\Re z>0$, $z\ne1$ one has

$$
\operatorname{Res}_{s=z}F(s)
=\frac{n_Q(z)-n_{Q,d}(z)}{\varphi(Q) z(1-z)} . \tag{5.2}
$$
The source adds (after the proof): $E$ is real and measurable and $|E(v)|\ll_{d,Q}e^v$ for $v\ge0$.

## Proof

For the contribution of $n$ the integral starts at $\log n$. Direct integration gives

$$
\int_{\log n}^\infty (n^{-1}-e^{-v})e^{(1-s)v}\,dv
=\frac{n^{-s}}{s(s-1)}.
$$
The same integral at $\Re s$ gives absolute convergence after summing
against $\lambda_{d,Q}(n)\ge0$. The transforms of $v/\varphi(Q)$ and
$c_{d,Q}$ are $1/[\varphi(Q)(s-1)^2]$ and $c_{d,Q}/(s-1)$,
respectively. Substitution of (2.4) cancels the double pole and
gives (5.1). Since $c_{d,Q}=G_{d,Q}(1)$, the singularity at
$1$ is removable. Elsewhere in $\Re z>0$, each logarithmic derivative
contributes the order of its entire factor. The twisted orders enter
$G_{d,Q}$ with positive sign, the untwisted with negative sign.
Dividing by $z(z-1)$ gives (5.2).
