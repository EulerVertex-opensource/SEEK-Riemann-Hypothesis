---
type: theorem
title: "The Weierstrass function parametrizes the cubic curve"
status: draft
source:
  kind: textbook
  paper_id: silverman_arithmetic_elliptic_curves
  location: "Part 1: Theorem VI.3.1(b),(c), §VI.3, p. 165 (PDF p. 185); part 2: Proposition VI.3.6(b) (surjectivity, proved on p. 170), p. 170 (PDF p. 190)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda\subset\mathbb C`$ be a lattice. Let
```math
\wp(z)=\frac1{z^2}+\sum_{\omega\in\Lambda\setminus\{0\}}\left(\frac1{(z-\omega)^2}-\frac1{\omega^2}\right)
```
be its Weierstrass function, and put $`g_2=60\sum_{\omega\in\Lambda\setminus\{0\}}\omega^{-4}`$ and $`g_3=140\sum_{\omega\in\Lambda\setminus\{0\}}\omega^{-6}`$. Then:

1. $`\wp`$ is holomorphic on the open set $`\mathbb C\setminus\Lambda`$, has a double pole at each point of $`\Lambda`$, is even, $`\wp(-z)=\wp(z)`$, and is $`\Lambda`$-periodic, $`\wp(z+\lambda)=\wp(z)`$ for all $`z\in\mathbb C\setminus\Lambda`$ and $`\lambda\in\Lambda`$.
2. For every $`(x,y)\in\mathbb C^2`$ with $`y^2=4x^3-g_2x-g_3`$ there is $`w\in\mathbb C\setminus\Lambda`$ with

   $`\displaystyle \wp(w)=x,\qquad \wp'(w)=y .`$
