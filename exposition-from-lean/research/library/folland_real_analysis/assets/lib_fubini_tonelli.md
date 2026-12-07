---
type: theorem
title: "Fubini theorem for integrable functions on a product of sigma-finite measure spaces"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 2.37(b) (The Fubini-Tonelli Theorem), §2.5 Product Measures, p. 67 (PDF p. 99)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ and $`(Y,\mathcal N,\nu)`$ be $`\sigma`$-finite measure spaces and let $`\mu\otimes\nu`$ be the product measure on the product $`\sigma`$-algebra $`\mathcal M\otimes\mathcal N`$. Let $`f\colon X\times Y\to\mathbb C`$ be $`\mathcal M\otimes\mathcal N`$-measurable and integrable for $`\mu\otimes\nu`$, that is $`\int_{X\times Y}|f|\,d(\mu\otimes\nu)<\infty`$. Then for $`\mu`$-almost every $`x`$ the function $`y\mapsto f(x,y)`$ is $`\nu`$-integrable, for $`\nu`$-almost every $`y`$ the function $`x\mapsto f(x,y)`$ is $`\mu`$-integrable, the almost everywhere defined functions $`x\mapsto\int_Y f(x,y)\,d\nu(y)`$ and $`y\mapsto\int_X f(x,y)\,d\mu(x)`$ are integrable for $`\mu`$ and $`\nu`$ respectively, and

```math
\int_X\int_Y f(x,y)\,d\nu(y)\,d\mu(x)=\int_{X\times Y}f\,d(\mu\otimes\nu)=\int_Y\int_X f(x,y)\,d\mu(x)\,d\nu(y).
```

In particular this applies when $`\mu`$ and $`\nu`$ are finite measures and $`f`$ is measurable and bounded.
