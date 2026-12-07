---
type: theorem
title: "Simultaneous unitary diagonalization of commuting normal matrices"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "Theorem 2.5.5, §2.5, p. 103 (PDF p. 117); converse direction: Theorem 1.3.19, §1.3, p. 52 (PDF p. 66)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathcal F`$ be a family (finite or infinite) of $`n\times n`$ complex normal matrices, that is, $`AA^*=A^*A`$ for every $`A\in\mathcal F`$. Then the matrices in $`\mathcal F`$ commute pairwise if and only if there is a single unitary matrix $`U`$ such that $`U^*AU`$ is diagonal for every $`A\in\mathcal F`$.

Equivalently, a family of pairwise commuting normal operators on a finite-dimensional complex inner product space admits an orthonormal basis consisting of common eigenvectors of all operators in the family.
