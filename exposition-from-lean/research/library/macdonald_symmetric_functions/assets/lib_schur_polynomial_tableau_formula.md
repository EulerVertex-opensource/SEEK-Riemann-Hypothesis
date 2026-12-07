---
type: theorem
title: "Schur polynomials as sums over semistandard tableaux"
status: draft
source:
  kind: textbook
  paper_id: macdonald_symmetric_functions
  location: "Ch. I §5, (5.12), p. 73 (PDF p. 84), with (3.1), p. 40 (PDF p. 51) and the tableau definition in §1, p. 5 (PDF p. 16)"
depends_on: []
uses_definitions: [lib_alternant]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge0`$, let $`x_1,\dots,x_n`$ be indeterminates, and let $`\lambda=(\lambda_1\ge\lambda_2\ge\cdots)`$ be a partition of length at most $`n`$. A (semistandard, or column-strict) tableau of shape $`\lambda`$ with entries in $`\{1,\dots,n\}`$ is a filling of the Young diagram $`\{(r,c):r\ge1,\ 1\le c\le\lambda_r\}`$ by elements of $`\{1,\dots,n\}`$ whose entries weakly increase along each row (left to right, increasing $`c`$) and strictly increase down each column (increasing $`r`$). For such a tableau $`Y`$ put $`x^Y=\prod_{i=1}^n x_i^{m_i(Y)}`$, where $`m_i(Y)`$ is the number of cells of $`Y`$ with entry $`i`$. With the [alternants](../definitions/lib_alternant.md) $`a_\delta=\det(x_i^{n-j})_{1\le i,j\le n}`$ and $`a_{\lambda+\delta}=\det(x_i^{\lambda_j+n-j})_{1\le i,j\le n}`$, one has the polynomial identity

```math
a_\delta\cdot\sum_{Y}x^Y=a_{\lambda+\delta}\qquad\text{in }\mathbb Z[x_1,\dots,x_n],
```

the sum running over all semistandard tableaux $`Y`$ of shape $`\lambda`$ with entries in $`\{1,\dots,n\}`$; that is, the Schur polynomial $`s_\lambda=a_{\lambda+\delta}/a_\delta`$ equals $`\sum_Y x^Y`$. For $`n=0`$ both sides equal $`1`$.
