---
type: theorem
title: "Schur's unitary triangularization theorem"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "Theorem 2.3.1 (Schur), §2.3, p. 79 (PDF p. 93)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ be a complex $`n\times n`$ matrix with eigenvalues $`\lambda_1,\dots,\lambda_n`$, listed with algebraic multiplicity in any prescribed order. Then there is a unitary matrix $`U`$ such that $`U^*AU=T`$ is upper triangular with diagonal entries $`T_{ii}=\lambda_i`$ for $`i=1,\dots,n`$. In particular every complex square matrix is unitarily similar to an upper triangular matrix, and its trace and determinant are the sum and the product of the diagonal entries of $`T`$.
