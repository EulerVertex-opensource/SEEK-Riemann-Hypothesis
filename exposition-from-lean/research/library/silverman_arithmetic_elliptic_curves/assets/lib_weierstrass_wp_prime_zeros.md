---
type: theorem
title: "Zeros of the derivative of the Weierstrass function"
status: draft
source:
  kind: textbook
  paper_id: silverman_arithmetic_elliptic_curves
  location: "Assembled: Theorem VI.3.1(b),(c) and its proof, pp. 165-166 (PDF 185-186); proof of Proposition VI.3.6(a),(b), p. 170 (PDF 190); order = number of zeros, Theorem VI.2.2(b) and the Definition on p. 164 (PDF 184)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Lambda=\mathbb Z\omega_1+\mathbb Z\omega_2\subset\mathbb C`$ be a lattice and let $`\wp`$ be its Weierstrass function. The derivative $`\wp'`$ is an odd elliptic function for $`\Lambda`$ of order $`3`$, whose poles are triple poles at the points of $`\Lambda`$. Its zeros are simple and are exactly the points of $`\tfrac12\Lambda\setminus\Lambda`$; modulo $`\Lambda`$ they are $`\omega_1/2`$, $`\omega_2/2`$ and $`(\omega_1+\omega_2)/2`$. Equivalently, for $`z\in\mathbb C\setminus\Lambda`$,
```math
\wp'(z)=0\quad\Longleftrightarrow\quad 2z\in\Lambda.
```
