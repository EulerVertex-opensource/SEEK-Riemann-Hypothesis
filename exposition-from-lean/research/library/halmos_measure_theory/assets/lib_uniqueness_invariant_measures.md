---
type: theorem
title: "Uniqueness of invariant measures on a measurable group"
status: draft
source:
  kind: textbook
  paper_id: halmos_measure_theory
  location: "§60 (Uniqueness), Theorem B and the remark after it, p. 263 (PDF p. 273); definition of measurable group, §59, p. 257 (PDF p. 267); Theorem 60.A, p. 262 (PDF p. 272)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a group equipped with a $`\sigma`$-algebra $`\mathcal S`$ such that the multiplication map $`G\times G\to G`$ is measurable for $`\mathcal S\otimes\mathcal S`$ and the inversion map $`G\to G`$ is measurable. Let $`\mu`$ and $`\nu`$ be $`\sigma`$-finite measures on $`(G,\mathcal S)`$ that are left invariant, that is, $`\mu(gE)=\mu(E)`$ and $`\nu(gE)=\nu(E)`$ for all $`g\in G`$ and $`E\in\mathcal S`$. If $`E_0\in\mathcal S`$ satisfies $`0<\nu(E_0)<\infty`$, then

```math
\mu(E)=\frac{\mu(E_0)}{\nu(E_0)}\,\nu(E)\qquad\text{for every }E\in\mathcal S.
```

In particular, if $`\nu\ne0`$, then $`\mu=c\,\nu`$ for a constant $`c\in[0,\infty)`$. The same holds for right invariant measures.
