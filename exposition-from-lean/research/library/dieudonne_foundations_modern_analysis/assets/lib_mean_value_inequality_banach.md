---
type: theorem
title: "Mean value inequality for vector-valued functions of a real variable"
status: draft
source:
  kind: textbook
  paper_id: dieudonne_foundations_modern_analysis
  location: "(8.5.2) with (8.5.1), §8.5, pp. 158-160 (PDF pp. 169-171); constancy: (8.6.1), §8.6, p. 162 (PDF p. 173)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`X`$ be a real or complex normed space, let $`a< b`$ be real numbers, and let $`f\colon[a,b]\to X`$ be continuous and differentiable at every point of $`(a,b)`$. If $`M\ge0`$ satisfies $`\lVert f'(t)\rVert\le M`$ for every $`t\in(a,b)`$, then

```math
\lVert f(b)-f(a)\rVert\le M\,(b-a).
```

In particular, a function $`f\colon\mathbb R\to X`$ that is differentiable at every point with $`f'(t)=0`$ for every $`t`$ is constant.
