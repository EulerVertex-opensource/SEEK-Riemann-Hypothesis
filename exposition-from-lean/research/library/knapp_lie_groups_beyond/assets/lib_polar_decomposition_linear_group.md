---
type: theorem
title: "Global Cartan decomposition of a linear group stable under conjugate transpose"
status: draft
source:
  kind: textbook
  paper_id: knapp_lie_groups_beyond
  location: "Proposition 1.143, §I.17, p. 116 (PDF p. 134); smoothness of the inverse: Proposition 7.14, §VII.1, p. 443 (PDF p. 461) for connected G, and Example 4 of §VII.2, p. 447 (PDF p. 465) for the polynomial-zero-locus case [2nd edition]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G\subseteq\mathrm{GL}_n(\mathbb C)`$ be a closed subgroup that is the set of common zeros of a family of real polynomials in the real and imaginary parts of the matrix entries, and suppose that $`G`$ is stable under conjugate transpose $`g\mapsto g^*`$. Let $`\mathfrak g\subseteq M_n(\mathbb C)`$ be its Lie algebra, $`K=G\cap U(n)`$, and $`\mathfrak p=\{X\in\mathfrak g:X^*=X\}`$. Then the map

```math
K\times\mathfrak p\to G,\qquad (k,X)\mapsto k\exp X,
```

is a homeomorphism (indeed a diffeomorphism). In particular every $`g\in G`$ can be written as $`g=kz`$ with $`k\in K`$ and $`z=\exp X`$ positive definite, $`X\in\mathfrak p`$.
