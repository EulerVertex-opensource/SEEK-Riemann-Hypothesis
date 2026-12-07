---
type: theorem
title: "Finiteness of class numbers of linear algebraic groups"
status: draft
source:
  kind: paper
  paper_id: borel_finiteness_properties
  location: "Theorem 5.1 with its proof, §5, p. 19 (PDF p. 16); notation G_A^∞, c(G): §1.2, p. 6-7 (PDF p. 3-4); commensurability: Proposition 1.7, p. 8 (PDF p. 5)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a linear algebraic group defined over a number field $`k`$, let $`\mathbb A_{k,f}`$ be the ring of finite adeles of $`k`$, and let $`K`$ be an open compact subgroup of $`G(\mathbb A_{k,f})`$. Then the double coset space

```math
G(k)\backslash G(\mathbb A_{k,f})/K
```

is finite, where $`G(k)`$ is embedded diagonally in $`G(\mathbb A_{k,f})`$. Equivalently, $`G(\mathbb A_k)`$ is the union of finitely many double cosets $`G(k)\,x_i\,G(k\otimes_{\mathbb Q}\mathbb R)K`$.
