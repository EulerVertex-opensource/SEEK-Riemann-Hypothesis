---
type: theorem
title: "Jacobi's identity for complementary principal minors of the inverse"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "§0.8.4 (Minors of the inverse), p. 21 (PDF p. 35); notation and empty-minor convention §0.7.1, p. 17 (PDF p. 31)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be a nonsingular $`n\times n`$ complex matrix, let $`\alpha\subseteq\{1,\dots,n\}`$, and let $`\alpha^c=\{1,\dots,n\}\setminus\alpha`$. Write $`M[\gamma]`$ for the principal submatrix of a matrix $`M`$ with rows and columns indexed by $`\gamma`$, with the convention that the determinant of the empty matrix is $`1`$. Then

```math
\det A^{-1}[\alpha]=\frac{\det A[\alpha^c]}{\det A}.
```
