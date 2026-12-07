---
type: theorem
title: "Tonelli theorem for nonnegative functions on a product of sigma-finite measure spaces"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 2.37(a) (The Fubini-Tonelli Theorem), §2.5 Product Measures, p. 67 (PDF p. 99)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ and $`(Y,\mathcal N,\nu)`$ be $`\sigma`$-finite measure spaces and let $`\mu\otimes\nu`$ be the product measure on the product $`\sigma`$-algebra $`\mathcal M\otimes\mathcal N`$. Let $`\Phi\colon X\times Y\to[0,\infty]`$ be $`\mathcal M\otimes\mathcal N`$-measurable. Then the functions

```math
x\mapsto\int_Y\Phi(x,y)\,d\nu(y)\qquad\text{and}\qquad y\mapsto\int_X\Phi(x,y)\,d\mu(x)
```

are $`\mathcal M`$-measurable and $`\mathcal N`$-measurable respectively (with values in $`[0,\infty]`$), and

```math
\int_X\int_Y\Phi(x,y)\,d\nu(y)\,d\mu(x)=\int_{X\times Y}\Phi\,d(\mu\otimes\nu)=\int_Y\int_X\Phi(x,y)\,d\mu(x)\,d\nu(y).
```

In particular this applies when $`\mu`$ and $`\nu`$ are finite measures.
