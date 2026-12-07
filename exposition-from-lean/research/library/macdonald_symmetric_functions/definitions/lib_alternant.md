---
type: definition
title: "Alternants $a_\\alpha$ and the alternant $a_{\\lambda+\\delta}$ of a partition"
status: draft
source:
  kind: textbook
  paper_id: macdonald_symmetric_functions
  location: "Ch. I §3, (3.1) and preceding text, p. 40 (PDF p. 51)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge0`$ and let $`x_1,\dots,x_n`$ be variables (or elements of a commutative ring). For $`\alpha=(\alpha_1,\dots,\alpha_n)\in\mathbb N^n`$ the alternant is

```math
a_\alpha=a_\alpha(x_1,\dots,x_n)=\det\bigl(x_i^{\alpha_j}\bigr)_{1\le i,j\le n}=\sum_{w\in S_n}\mathrm{sgn}(w)\,x_{w(1)}^{\alpha_1}\cdots x_{w(n)}^{\alpha_n},
```

with $`x^0=1`$; for $`n=0`$ the empty determinant is $`1`$. Put $`\delta=(n-1,n-2,\dots,1,0)`$. For a partition $`\lambda=(\lambda_1\ge\lambda_2\ge\cdots)`$ of length $`\ell(\lambda)\le n`$,

```math
a_{\lambda+\delta}=\det\bigl(x_i^{\lambda_j+n-j}\bigr)_{1\le i,j\le n},
```

and $`a_\delta=\prod_{1\le i< j\le n}(x_i-x_j)`$ is the Vandermonde determinant. The Schur polynomial is $`s_\lambda=a_{\lambda+\delta}/a_\delta`$; when $`\ell(\lambda)>n`$ one sets $`s_\lambda(x_1,\dots,x_n)=0`$.
