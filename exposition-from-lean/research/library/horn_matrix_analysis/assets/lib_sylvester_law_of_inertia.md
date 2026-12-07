---
type: theorem
title: "Sylvester's law of inertia"
status: draft
source:
  kind: textbook
  paper_id: horn_matrix_analysis
  location: "Theorem 4.5.8, §4.5, p. 223 (PDF p. 237); inertia Definition 4.5.6, p. 221 (PDF p. 235)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`A`$ and $`B`$ be $`n\times n`$ complex Hermitian matrices. There is a nonsingular matrix $`S`$ with $`B=S^*AS`$ (where $`S^*`$ is the conjugate transpose of $`S`$) if and only if $`A`$ and $`B`$ have the same inertia, that is, the same number of positive eigenvalues, the same number of negative eigenvalues and the same number of zero eigenvalues, each counted with multiplicity.
