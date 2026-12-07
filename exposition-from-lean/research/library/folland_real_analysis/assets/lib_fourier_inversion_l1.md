---
type: theorem
title: "Fourier inversion theorem for integrable functions with integrable transform"
status: draft
source:
  kind: textbook
  paper_id: folland_real_analysis
  location: "Theorem 8.26 (The Fourier Inversion Theorem), §8.3 The Fourier Transform (PDF p. 326); definitions PDF pp. 323, 325"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge1`$. For $`f\in L^1(\mathbb R^n)`$ define its Fourier transform $`\widehat f(\xi)=\int_{\mathbb R^n}f(x)e^{-2\pi i\,\xi\cdot x}\,dx`$. If $`f\in L^1(\mathbb R^n)`$ and $`\widehat f\in L^1(\mathbb R^n)`$, then $`f`$ agrees almost everywhere with a continuous function $`f_0`$, and for every $`x\in\mathbb R^n`$

```math
f_0(x)=\int_{\mathbb R^n}\widehat f(\xi)\,e^{2\pi i\,\xi\cdot x}\,d\xi .
```
