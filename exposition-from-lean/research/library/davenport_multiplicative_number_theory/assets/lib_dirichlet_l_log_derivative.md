---
type: theorem
title: "Logarithmic derivative of a Dirichlet L-function"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "§14, p. 88 (PDF p. 99) for −L'/L; Euler product and L ≠ 0 for real s > 1: §4, p. 31 (PDF p. 42); σ > 1: §5, p. 37 (PDF p. 48); Λ: §7 (2), p. 55 (PDF p. 66)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`q\ge1`$ be an integer and let $`\chi`$ be a Dirichlet character modulo $`q`$. For $`\mathrm{Re}s>1`$ the Euler product
```math
L(s,\chi)=\prod_p\bigl(1-\chi(p)p^{-s}\bigr)^{-1}
```
converges absolutely, so $`L(s,\chi)\ne0`$ there, and
```math
-\frac{L'(s,\chi)}{L(s,\chi)}=\sum_{n=1}^{\infty}\frac{\chi(n)\Lambda(n)}{n^s},
```
the series converging absolutely. Here $`\Lambda`$ is the von Mangoldt function: $`\Lambda(n)=\log p`$ if $`n`$ is a power of a prime $`p`$, and $`\Lambda(n)=0`$ otherwise.
