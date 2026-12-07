---
type: theorem
title: "Jacobian of the LDU decomposition of a complex matrix"
status: draft
source:
  kind: textbook
  paper_id: mathai_jacobians_matrix_transformations
  location: "Real LU: Thm 2.6(a), §2.1.1, p. 92 (PDF p. 54); with Thm 2.1(b), pp. 83-84 (PDF pp. 49-50). Complex: only Thm 3.18, p. 211 (PDF p. 113)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$. Identify each complex variable with two real variables and use the corresponding Lebesgue measures. Write $`dZ`$ for Lebesgue measure on the space $`\mathbb C^{n\times n}`$ of complex $`n\times n`$ matrices. For a lower unitriangular complex matrix $`L`$ (ones on the diagonal, free entries $`l_{ij}`$ for $`i>j`$) write $`dL=\prod_{i>j}dl_{ij}`$; for an upper unitriangular complex matrix $`U`$ (free entries $`u_{ij}`$ for $`i< j`$) write $`dU=\prod_{i< j}du_{ij}`$; and for a diagonal matrix $`D=\mathrm{diag}(d_1,\dots,d_n)`$ write $`dD=\prod_i dd_i`$.

The map $`(L,D,U)\mapsto Z=LDU`$ is a bijection from the set of triples with $`L`$ lower unitriangular, $`D`$ invertible diagonal and $`U`$ upper unitriangular onto the set of matrices whose leading principal minors are all nonzero, a set whose complement in $`\mathbb C^{n\times n}`$ is Lebesgue-null, and

```math
dZ=\prod_{i=1}^{n}|d_i|^{4(n-i)}\,dL\,dD\,dU.
```

Equivalently, for every Borel function $`f\colon\mathbb C^{n\times n}\to[0,\infty]`$,

```math
\int_{\mathbb C^{n\times n}}f(Z)\,dZ=\int f(LDU)\prod_{i=1}^n|d_i|^{4(n-i)}\,dL\,dD\,dU.
```

For real matrices the corresponding factor is $`\prod_{i=1}^n|d_i|^{2(n-i)}`$.
