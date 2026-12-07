---
type: theorem
title: "Splitting fields of separable polynomials are Galois, and the norm is the product of the Galois conjugates"
status: draft
source:
  kind: textbook
  paper_id: lang_algebra
  location: "Ch. V Thm 3.3 (NOR 2), p. 237 (PDF p. 252) and §4 p. 241 (PDF p. 256); Ch. VI §1 def. and Thm 1.2, p. 262 (PDF p. 276); Ch. VI §5 pp. 284-285, Prop. 5.6 p. 288 (PDF pp. 298-302)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field and let $`L`$ be a field extension of $`F`$.

1. If $`L`$ is a splitting field over $`F`$ of a nonzero separable polynomial $`f\in F[X]`$, then $`L/F`$ is a finite Galois extension: $`[L:F]<\infty`$ and the fixed field of $`\mathrm{Gal}(L/F)=\mathrm{Aut}_F(L)`$ is $`F`$, so that $`|\mathrm{Gal}(L/F)|=[L:F]`$.
2. If $`L/F`$ is a finite Galois extension, then for every $`y\in L`$ the norm $`\mathrm{N}_{L/F}(y)\in F`$, defined as the determinant of the $`F`$-linear map $`L\to L`$, $`x\mapsto yx`$, satisfies

```math
\mathrm{N}_{L/F}(y)=\prod_{\sigma\in\mathrm{Gal}(L/F)}\sigma(y)
```

in $`L`$, where $`F`$ is identified with its image in $`L`$.
