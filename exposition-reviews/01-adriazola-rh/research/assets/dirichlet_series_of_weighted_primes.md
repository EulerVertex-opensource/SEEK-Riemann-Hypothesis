---
type: lemma
title: "Dirichlet series of the Legendre-weighted primes and the centering constant"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 2.1, eq. (2.4), p. 4"
depends_on: []
uses_definitions: [legendre_weighted_von_mangoldt, regularized_log_derivative_average]
tags: [part1_analytic]
---
Let $Q\ge1$ and let $d$ be an odd prime coprime to $Q$. For $\Re s>1$,

$$
\sum_{n\ge1}\lambda_{d,Q}(n)n^{-s}=\frac1{\varphi(Q)}\sum_{\eta\bmod Q}\left(\frac{L_{\eta\chi_d}'}{L_{\eta\chi_d}}-\frac{L_\eta'}{L_\eta}\right)(s) =G_{d,Q}(s)+\frac{s}{\varphi(Q)(s-1)}. \tag{2.4}
$$
All logarithmic derivatives in $G_{d,Q}$ are regular at $1$, (2.4) is real on $(1,\infty)$, and $c_{d,Q}=\Re G_{d,Q}(1)=G_{d,Q}(1)$.

## Proof

The source's argument (Section 2.1):

Let $Q\ge1$ and let $d$ be an odd prime coprime to $Q$. Write $L_\eta(s)=L(s,\eta)$, with characters extended by zero on nonunits and the Euler product taken at the indicated level. By classical continuation and nonvanishing for Dirichlet $L$-functions, the only singularity in $\Re s\ge1$ is the pole at $1$ for the principal character, and there are no zeros there. To remove the pole, set

$$
D_\eta(s)=
\begin{cases}
(s-1)L(s,\eta),&\eta\text{ principal},\\
L(s,\eta),&\eta\text{ nonprincipal}.
\end{cases}
$$
Each $D_\eta$ is entire and $D_\eta(1)\ne0$. Each twist $\eta\chi_d$ is nonprincipal at level $Qd$. By the Chinese remainder theorem it takes the value $-1$ on an integer congruent to $1$ modulo $Q$ and to a quadratic nonresidue modulo $d$.

For the principal character, $D'_1/D_1=L'_1/L_1+1/(s-1)$. The constant $-1$ in (2.3) supplies the remaining term in $s/(s-1)$. All logarithmic derivatives in (2.3) are regular at $1$, and (2.4) is real on $(1,\infty)$. Passing to the limit gives $c_{d,Q}=\Re G_{d,Q}(1)=G_{d,Q}(1)$.
