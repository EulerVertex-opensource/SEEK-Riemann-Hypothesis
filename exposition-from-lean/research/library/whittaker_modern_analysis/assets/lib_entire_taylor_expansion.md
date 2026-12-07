---
type: theorem
title: "Taylor expansion of an entire function"
status: draft
source:
  kind: textbook
  paper_id: whittaker_modern_analysis
  location: "§5.4 (Taylor's Theorem), pp. 93–94 (PDF pp. 107–108), including the Maclaurin footnote on p. 94. §5.64, p. 106 (PDF p. 120), for integral functions and infinite radius. §5.22, pp. 89–90 (PDF pp. 103–104), with the general nth derivative on p. 90. §2.6, p. 30 (PDF p. 44), for absolute convergence. §5.12, pp. 83–84 (PDF pp. 97–98), for analyticity. [3rd edition (1920)]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`f\colon\mathbb C\to\mathbb C`$ be complex differentiable at every point of $`\mathbb C`$ (an entire function). Then $`f`$ has complex derivatives $`f^{(n)}`$ of every order $`n\ge0`$, and for every $`z\in\mathbb C`$ the series $`\sum_{n\ge0}\frac{f^{(n)}(0)}{n!}z^n`$ converges absolutely, with

```math
f(z)=\sum_{n=0}^{\infty}\frac{f^{(n)}(0)}{n!}\,z^n .
```

In particular, two entire functions $`f,g`$ with $`f^{(n)}(0)=g^{(n)}(0)`$ for every $`n\ge0`$ are equal on all of $`\mathbb C`$.
