---
type: theorem
title: "Minkowski's inequality for integrals"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 6.19(a) (Minkowski's Inequality for Integrals), §6.3 Some Useful Inequalities (PDF pp. 256-257; the copy read is a reflowed e-book without printed page numbers, so no printed page is given); measurability of the two section integrals and equality for p = 1 from Tonelli, Theorem 2.37(a) (rechecked 2026-12-01)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ and $`(Y,\mathcal N,\nu)`$ be $`\sigma`$-finite measure spaces, let $`f\colon X\times Y\to[0,\infty]`$ be $`\mathcal M\otimes\mathcal N`$-measurable, and let $`1\le p<\infty`$. Then the functions $`x\mapsto\int_Yf(x,y)\,d\nu(y)`$ on $`X`$ and $`y\mapsto\int_Xf(x,y)^p\,d\mu(x)`$ on $`Y`$ are measurable, and

```math
\left[\int_X\left(\int_Yf(x,y)\,d\nu(y)\right)^p d\mu(x)\right]^{1/p}
\le\int_Y\left[\int_Xf(x,y)^p\,d\mu(x)\right]^{1/p}d\nu(y).
```

For $`p=1`$ the two sides are equal, by Tonelli's theorem.
