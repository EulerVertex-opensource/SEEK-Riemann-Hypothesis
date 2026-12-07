---
type: theorem
title: "Off-diagonal block determinant bound for positive semidefinite block matrices"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "§7.7, Exercise after Theorem 7.7.6, p. 473 (PDF p. 487); positive definite case only, stated as an exercise"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`P,Q,A`$ be $`n\times n`$ complex matrices and suppose that the $`2n\times 2n`$ block matrix
```math
M=\begin{pmatrix}P&A\\ A^*&Q\end{pmatrix}
```
is Hermitian positive semidefinite, where $`A^*`$ is the conjugate transpose of $`A`$. Then
```math
|\det A|^2\le\det P\,\det Q .
```
Here $`\det P\ge0`$ and $`\det Q\ge0`$, since $`P`$ and $`Q`$ are principal submatrices of $`M`$ and hence positive semidefinite. If $`P`$ is positive definite this follows from $`Q-A^*P^{-1}A\succeq0`$ (the Schur complement); if $`P`$ is singular, then $`\det A=0`$.
