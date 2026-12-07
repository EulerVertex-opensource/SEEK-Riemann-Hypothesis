---
type: theorem
title: "Corestriction after restriction is multiplication by the index"
status: draft
source:
  kind: textbook
  paper_id: serre_galois_cohomology
  location: "Ch. I, §2.4, sentence before Proposition 9 and Proposition 9, p. 12 (PDF p. 20); corestriction via induced modules §2.5, pp. 13-14 (PDF pp. 21-22)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a profinite group, let $`H\le G`$ be an open subgroup (so the index $`[G:H]`$ is finite), and let $`A`$ be a discrete $`G`$-module, that is, an abelian group with an action of $`G`$ by group automorphisms such that the stabilizer of every element of $`A`$ is open in $`G`$. For $`n\ge0`$ let $`H^n(G,A)`$ be the cohomology of the complex of continuous inhomogeneous cochains $`G^n\to A`$, and similarly for $`H`$ acting on $`A`$ by restriction. Let $`\mathrm{res}\colon H^n(G,A)\to H^n(H,A)`$ be the restriction map, induced by restricting cochains to $`H^n`$, and let $`\mathrm{cor}\colon H^n(H,A)\to H^n(G,A)`$ be the corestriction map. Then

```math
\mathrm{cor}\circ\mathrm{res}=[G:H]\cdot\mathrm{id}\qquad\text{on }H^n(G,A).
```

In particular, if $`x\in H^n(G,A)`$ satisfies $`\mathrm{res}(x)=0`$, then $`[G:H]\,x=0`$.
