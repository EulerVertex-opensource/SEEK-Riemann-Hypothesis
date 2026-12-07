---
type: theorem
title: "Commutativity of the spherical Hecke algebra"
status: draft
source:
  kind: paper
  paper_id: satake_spherical_functions
  location: "Theorem 6, §8.3, p. 45 (PDF p. 42), with the algebra and convolution of §5.1, p. 23 (PDF p. 20), Theorem 1, p. 23 (PDF p. 20), and the set-up of §8.2, p. 43 (PDF p. 40); standing hypothesis on k: Notations and Conventions, p. 8 (PDF p. 5)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a non-archimedean local field with ring of integers $`\mathcal O`$, let $`n\ge1`$, and put $`G=\mathrm{GL}_n(F)`$ and $`K=\mathrm{GL}_n(\mathcal O)`$. Let $`\mathcal H(G,K)`$ be the space of compactly supported functions $`f:G\to\mathbb C`$ with $`f(kgk')=f(g)`$ for all $`k,k'\in K`$, $`g\in G`$, with the convolution product

```math
(f_1*f_2)(g)=\int_G f_1(h)\,f_2(h^{-1}g)\,dh,
```

for the Haar measure $`dh`$ on $`G`$ normalized by $`\mathrm{vol}(K)=1`$. Then $`\mathcal H(G,K)`$ is a commutative algebra.
