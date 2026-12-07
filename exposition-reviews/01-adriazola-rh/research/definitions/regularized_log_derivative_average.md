---
type: definition
title: "Definition (regularized logarithmic-derivative average and centering constant)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 2.1, eq. (2.3), p. 4"
depends_on: [legendre_weighted_von_mangoldt]
tags: [part1_analytic]
---
Let $Q\ge1$ and let $d$ be an odd prime coprime to $Q$. Write $L_\eta(s)=L(s,\eta)$, with characters extended by zero on nonunits and the Euler product taken at the indicated level. By classical continuation and nonvanishing for Dirichlet $L$-functions, the only singularity in $\Re s\ge1$ is the pole at $1$ for the principal character, and there are no zeros there. To remove the pole, set

$$
D_\eta(s)=
\begin{cases}
(s-1)L(s,\eta),&\eta\text{ principal},\\
L(s,\eta),&\eta\text{ nonprincipal}.
\end{cases}
$$

Each $D_\eta$ is entire and $D_\eta(1)\ne0$. Each twist $\eta\chi_d$ is nonprincipal at level $Qd$. By the Chinese remainder theorem it takes the value $-1$ on an integer congruent to $1$ modulo $Q$ and to a quadratic nonresidue modulo $d$.

With the weights in (2.1), put

$$
G_{d,Q}(s)=\frac1{\varphi(Q)}\left[
\sum_{\eta\bmod Q}\left(\frac{D'_{\eta\chi_d}}{D_{\eta\chi_d}}
-\frac{D'_\eta}{D_\eta}\right)(s)-1\right]. \tag{2.3}
$$

The **centering constant** is $c_{d,Q}=G_{d,Q}(1)$ (real; see Section 2.1).
