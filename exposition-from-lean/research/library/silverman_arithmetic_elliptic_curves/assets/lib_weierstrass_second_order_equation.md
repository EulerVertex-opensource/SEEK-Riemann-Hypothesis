---
type: theorem
title: "Second-order differential equation of the Weierstrass function"
status: draft
source:
  kind: textbook
  paper_id: silverman_arithmetic_elliptic_curves
  location: "Not stated as such; follows from Theorem VI.3.5(b) and Remark VI.3.5.1, p. 169 (PDF p. 189) by differentiation; equivalent to Exercise 6.5(a), p. 179 (PDF p. 199)"
depends_on: [lib_weierstrass_differential_equation]
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda\subset\mathbb C`$ be a lattice with Weierstrass function $`\wp`$ and invariant $`g_2=60\sum_{\omega\in\Lambda\setminus\{0\}}\omega^{-4}`$. Then for every $`z\in\mathbb C\setminus\Lambda`$,

```math
\wp''(z)=6\wp(z)^2-\frac{g_2}{2}.
```
