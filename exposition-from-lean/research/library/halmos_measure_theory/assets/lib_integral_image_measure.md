---
type: theorem
title: "Integration with respect to an image measure"
status: draft
source:
  kind: textbook
  paper_id: halmos_measure_theory
  location: "§39 (Measurable transformations), Theorem C, p. 163 (PDF p. 173); convention for ∫f dμ of non-integrable f, §25, p. 106 (PDF p. 116)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`(X,\mathcal M,\mu)`$ be a measure space, let $`(Y,\mathcal N)`$ be a measurable space, and let $`T\colon X\to Y`$ be measurable. Let $`T_*\mu`$ be the image measure on $`(Y,\mathcal N)`$, $`(T_*\mu)(E)=\mu(T^{-1}E)`$ for $`E\in\mathcal N`$.

1. For every $`\mathcal N`$-measurable $`f\colon Y\to[0,\infty]`$,

   $`\displaystyle \int_Yf\,d(T_*\mu)=\int_X f\circ T\,d\mu .`$

2. An $`\mathcal N`$-measurable $`f\colon Y\to\mathbb C`$ is $`T_*\mu`$-integrable if and only if $`f\circ T`$ is $`\mu`$-integrable, and then

   $`\displaystyle \int_Yf\,d(T_*\mu)=\int_X f\circ T\,d\mu .`$

In particular, if $`X=Y`$ and $`T_*\mu=\mu`$, then $`\int_Xf\,d\mu=\int_Xf\circ T\,d\mu`$ for every $`\mu`$-integrable $`f`$, and $`f\circ T`$ is $`\mu`$-integrable.
