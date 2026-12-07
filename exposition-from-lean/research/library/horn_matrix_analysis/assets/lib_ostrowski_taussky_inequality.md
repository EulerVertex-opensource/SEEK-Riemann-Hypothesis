---
type: theorem
title: "Ostrowski–Taussky inequality"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "Theorem 7.8.7 (Ostrowski–Taussky), §7.8, p. 481 (PDF p. 495)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be an $`n\times n`$ complex matrix whose Hermitian part $`H(A)=\tfrac12(A+A^*)`$ is positive definite, where $`A^*`$ is the conjugate transpose of $`A`$. Then

```math
\det H(A)\le|\det A|.
```
