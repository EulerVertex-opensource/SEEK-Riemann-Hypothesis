---
type: theorem
title: "Hua's integral of a negative power of det(I + Z*Z)"
status: draft
source:
  kind: textbook
  paper_id: hua_harmonic_analysis
  location: "Not stated; bounded analogue Theorem 2.2.1, §2.2, p. 40 (PDF p. 45); method (2.2.3)-(2.2.6), pp. 41-42 (PDF pp. 46-47)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`m,k\ge1`$ be integers, identify the space $`\mathbb C^{m\times k}`$ of complex $`m\times k`$ matrices with $`\mathbb R^{2mk}`$ through real and imaginary parts of the entries, and let $`dZ`$ be Lebesgue measure. For every real $`\lambda>m+k-1`$,

```math
\int_{\mathbb C^{m\times k}}\det\left(I_k+Z^*Z\right)^{-\lambda}\,dZ=\prod_{j=0}^{m-1}\frac{\pi^{k}\,\Gamma(\lambda-j-k)}{\Gamma(\lambda-j)},
```

where $`Z^*`$ is the conjugate transpose of $`Z`$; the integral diverges for smaller $`\lambda`$. (Here $`\det(I_k+Z^*Z)=\det(I_m+ZZ^*)`$, and the right-hand side is symmetric in $`m`$ and $`k`$.)
