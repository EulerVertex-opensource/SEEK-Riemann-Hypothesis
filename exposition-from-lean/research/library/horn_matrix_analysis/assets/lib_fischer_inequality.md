---
type: theorem
title: "Fischer's determinant inequality"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "Theorem 7.8.3 (Fischer's inequality), §7.8, p. 478 (PDF p. 492); index-set form in §7.8 Problem 14, p. 485 (PDF p. 499). Positive definite case only."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let

```math
A=\begin{pmatrix}B&C\\ C^*&D\end{pmatrix}
```

be a complex Hermitian positive semidefinite matrix, partitioned with $`B`$ and $`D`$ square, where $`C^*`$ is the conjugate transpose of $`C`$. Then

```math
\det A\le\det B\,\det D.
```

Equivalently, since principal submatrices of a positive semidefinite matrix are positive semidefinite and simultaneous permutation of rows and columns preserves the determinant: if $`A`$ is an $`n\times n`$ Hermitian positive semidefinite matrix and $`\alpha,\beta\subseteq\{1,\dots,n\}`$ are disjoint, then $`\det A[\alpha\cup\beta]\le\det A[\alpha]\,\det A[\beta]`$, where $`A[\gamma]`$ is the principal submatrix with rows and columns in $`\gamma`$ and the determinant of the empty matrix is $`1`$.
