---
type: theorem
title: "Right equivariance of leading principal minors under upper triangular matrices"
status: draft
source:
  kind: textbook
  paper_id: goodman_symmetry_representations_invariants
  location: "Minor identity: proof of Thm 5.6.7, §5.6.2, p. 284 (PDF p. 304); minors defined App. B.2.5, p. 654 (PDF p. 671); function model: Thm 12.1.6, §12.1.3, pp. 549–550 (PDF pp. 567–568), Cor. 12.1.7, p. 550; Exercise 12.1.4 #5(a), p. 551 (PDF p. 569)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$, and for an $`n\times n`$ matrix $`x`$ over a commutative ring and $`1\le k\le n`$ let $`\Delta_k(x)`$ be the determinant of the upper left $`k\times k`$ submatrix of $`x`$. If $`b`$ is upper triangular and $`u`$ is lower triangular with all diagonal entries equal to $`1`$, then

```math
\Delta_k(uxb)=\Delta_k(x)\,b_{11}b_{22}\cdots b_{kk}\qquad(1\le k\le n).
```

Consequently, for a dominant weight $`\lambda=(\lambda_1\ge\lambda_2\ge\dots\ge\lambda_n)\in\mathbb Z^n`$ of $`\mathrm{GL}_n(\mathbb C)`$, the regular function

```math
f_\lambda(x)=\Delta_1(x)^{\lambda_1-\lambda_2}\Delta_2(x)^{\lambda_2-\lambda_3}\cdots\Delta_{n-1}(x)^{\lambda_{n-1}-\lambda_n}\det(x)^{\lambda_n}
```

on $`\mathrm{GL}_n(\mathbb C)`$ satisfies $`f_\lambda(uxb)=b_{11}^{\lambda_1}\cdots b_{nn}^{\lambda_n}f_\lambda(x)`$ for all invertible upper triangular $`b`$ and lower unitriangular $`u`$. It is, up to a scalar, the unique regular function on $`\mathrm{GL}_n(\mathbb C)`$ with this property, and it is a highest weight vector of weight $`\lambda`$, for the Borel subgroup of upper triangular matrices, in the representation of $`\mathrm{GL}_n(\mathbb C)`$ on regular functions by right translation; it generates the irreducible representation of highest weight $`\lambda`$.
