---
type: theorem
title: "Gaussian integral on $\\mathbb C^n$ with an accretive matrix"
status: draft
source:
  kind: textbook
  paper_id: folland_harmonic_phase_space
  location: "Appendix A, Theorem 1, p. 256 (PDF p. 266), applied on R^{2n}; the case A = I only: Theorem 3, p. 258 (PDF p. 268)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`n\ge0`$ and let $`A`$ be a complex $`n\times n`$ matrix whose Hermitian part is positive definite, that is, $`A+A^*`$ is positive definite, where $`A^*`$ is the conjugate transpose. Then $`A`$ is invertible, and for all $`b,c\in\mathbb C^n`$

```math
\int_{\mathbb C^n}\exp\bigl(-z^*Az+b^*z+z^*c\bigr)\,\frac{d\lambda(z)}{\pi^n}=(\det A)^{-1}\exp\bigl(b^*A^{-1}c\bigr),
```

where $`\lambda`$ is Lebesgue measure on $`\mathbb C^n\cong\mathbb R^{2n}`$, $`z^*`$ is the conjugate transpose of the column vector $`z`$, and the integral converges absolutely. For $`n=0`$ both sides equal $`1`$. In particular, taking $`b=0`$ and $`c=Aa`$, for every $`a\in\mathbb C^n`$

```math
\int_{\mathbb C^n}\exp\bigl(-z^*A(z-a)\bigr)\,\frac{d\lambda(z)}{\pi^n}=(\det A)^{-1}.
```
