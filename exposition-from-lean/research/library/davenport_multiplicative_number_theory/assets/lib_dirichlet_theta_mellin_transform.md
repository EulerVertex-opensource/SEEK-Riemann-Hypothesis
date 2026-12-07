---
type: theorem
title: "Mellin transform of the theta series of a Dirichlet character"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "§9, (7) and the display before it, p. 68 (PDF p. 79); odd analogue, p. 70 (PDF p. 81); interchange justified for ζ in §8, p. 61 (PDF p. 72)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`q\ge1`$ be an integer, let $`\chi`$ be a Dirichlet character modulo $`q`$, let $`a\in\{0,1\}`$, and for $`x>0`$ put
```math
\psi_a(x,\chi)=\sum_{n=1}^{\infty}n^a\chi(n)\,e^{-\pi n^2x/q}.
```
Let $`L(s,\chi)=\sum_{n\ge1}\chi(n)n^{-s}`$ for $`\mathrm{Re}s>1`$. Then for every $`s\in\mathbb C`$ with $`\mathrm{Re}s>1`$ the integral below converges absolutely, termwise integration is justified, and
```math
\int_0^\infty\psi_a(x,\chi)\,x^{(s+a)/2-1}\,dx=\left(\frac q\pi\right)^{(s+a)/2}\Gamma\!\left(\frac{s+a}2\right)L(s,\chi).
```
