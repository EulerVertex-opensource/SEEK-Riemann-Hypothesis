---
type: definition
title: "The Fischer pairing $\\langle P,F\\rangle=P(\\partial)F\\,(0)$"
status: draft
source:
  kind: paper
  paper_id: bargmann_hilbert_space_analytic
  location: "§1b, (1.2), (1.4)-(1.6), pp. 192-193 (PDF pp. 6-7); adjointness of z_k and d/dz_k: Theorem 3.1, §3d, p. 210 (PDF p. 24)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R`$ be a commutative ring and let $`(X_i)_{i\in\sigma}`$ be a family of variables indexed by a set $`\sigma`$. For a finitely supported exponent $`d\colon\sigma\to\mathbb N`$ write $`X^d=\prod_iX_i^{d(i)}`$, $`d!=\prod_i d(i)!`$ (a natural number, mapped into $`R`$), and $`[X^d]F`$ for the coefficient of $`X^d`$ in a polynomial or formal power series $`F`$. For a polynomial $`P\in R[X_i\mid i\in\sigma]`$ and a formal power series $`F\in R[[X_i\mid i\in\sigma]]`$, the Fischer pairing is
```math
\langle P,F\rangle=\bigl(P(\partial)F\bigr)(0)=\sum_{d}d!\,[X^d]P\,[X^d]F,
```
where $`P(\partial)`$ is obtained from $`P`$ by replacing each $`X_i`$ by the formal partial derivative $`\partial/\partial X_i`$, evaluation at $`0`$ takes the constant term, and the sum is finite because $`P`$ has finitely many nonzero coefficients. The two expressions agree because $`\partial^dX^b`$ has constant term $`d!`$ if $`b=d`$ and $`0`$ otherwise. The pairing is $`R`$-bilinear, and $`P\mapsto\langle P,\cdot\rangle`$ is an $`R`$-linear map from polynomials to $`R`$-linear functionals on power series.

Restricted to polynomials, $`\langle\cdot,\cdot\rangle`$ is a symmetric bilinear form for which the monomials are orthogonal and $`\langle X^d,X^d\rangle=d!`$. For $`R=\mathbb C`$ and finitely many variables $`z_1,\dots,z_n`$, Bargmann's inner product on the Fock space,
```math
\langle f,g\rangle_{\mathcal F}=\int_{\mathbb C^n}\overline{f(z)}\,g(z)\,\pi^{-n}e^{-|z|^2}\,dz,
```
satisfies $`\langle z^d,z^b\rangle_{\mathcal F}=d!\,\delta_{db}`$, so on polynomials $`\langle f,g\rangle_{\mathcal F}=\langle\bar f,g\rangle`$, where $`\bar f`$ has the complex conjugate coefficients of $`f`$.
