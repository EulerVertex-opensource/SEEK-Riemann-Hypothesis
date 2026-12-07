---
type: theorem
title: "Highest-weight matrix coefficient of $\\mathrm{GL}_n$ as a product of principal minors"
status: draft
source:
  kind: textbook
  paper_id: goodman_symmetry_representations_invariants
  location: "Thm 12.1.6 and Cor. 12.1.7, §12.1.3, pp. 549–550 (PDF pp. 567–568); Exercise 12.1.4 #5(a) (SL(n) only), p. 551 (PDF p. 569); minor identity in proof of Thm 5.6.7, p. 284 (PDF p. 304)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$ and let $`\lambda=(\lambda_1\ge\lambda_2\ge\dots\ge\lambda_n)\in\mathbb Z^n`$ be a dominant integral weight of $`\mathrm{GL}_n(\mathbb C)`$. Let $`(\pi_\lambda,V_\lambda)`$ be the irreducible rational representation of $`\mathrm{GL}_n(\mathbb C)`$ of highest weight $`\lambda`$ with respect to the diagonal torus and the Borel subgroup of upper triangular matrices, equipped with a $`\mathrm U(n)`$-invariant inner product, and let $`v_\lambda\in V_\lambda`$ be a highest-weight vector of norm $`1`$. For $`g\in\mathrm{GL}_n(\mathbb C)`$ and $`1\le k\le n`$ let $`\Delta_k(g)`$ be the determinant of the upper left $`k\times k`$ submatrix of $`g`$. Then for every $`g\in\mathrm{GL}_n(\mathbb C)`$,
```math
\langle\pi_\lambda(g)v_\lambda,v_\lambda\rangle
=\Delta_1(g)^{\lambda_1-\lambda_2}\,\Delta_2(g)^{\lambda_2-\lambda_3}\cdots\Delta_{n-1}(g)^{\lambda_{n-1}-\lambda_n}\,\det(g)^{\lambda_n}.
```
