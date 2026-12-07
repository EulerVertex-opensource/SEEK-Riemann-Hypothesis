---
type: theorem
title: "Gaussian integral with a complex symmetric matrix"
status: draft
source:
  kind: textbook
  paper_id: folland_harmonic_phase_space
  location: "Appendix A, Theorem 1, eq. (1), p. 256 (PDF p. 266); branch remark p. 257 (PDF p. 267)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be a complex symmetric $`n\times n`$ matrix whose real part $`\mathrm{Re}A`$ is positive definite. Then $`A`$ is invertible, and for every $`\xi\in\mathbb C^n`$

```math
\int_{\mathbb R^n}e^{-\pi x\cdot Ax-2\pi i\,\xi\cdot x}\,dx=(\det A)^{-1/2}\,e^{-\pi\,\xi\cdot A^{-1}\xi},
```

where $`dx`$ is Lebesgue measure, $`x\cdot y=\sum_j x_jy_j`$ is the bilinear (not Hermitian) pairing, and $`(\det A)^{-1/2}`$ is the branch defined by analytic continuation from the real positive definite matrices, on which it is the positive square root of $`(\det A)^{-1}`$; the set of such $`A`$ is convex, so this branch is well defined.
