---
type: definition
title: "Volume of the compact unitary group $U(n)$"
status: draft
source:
  kind: paper
  paper_id: macdonald_volume_compact
  location: "§1, formulas (1) and (2), p. 93 (PDF p. 2); proof §§2-4, pp. 93-95, ending with formula (8) and the computation of lambda(g/g_Z), p. 95 (PDF p. 4)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

For $`k\ge1`$ let $`\mathrm{vol}(S^{2k-1})=\dfrac{2\pi^k}{(k-1)!}`$ be the surface area of the unit sphere $`S^{2k-1}\subset\mathbb C^k=\mathbb R^{2k}`$. For $`n\ge0`$ the volume of the compact unitary group $`U(n)`$ is the real number

```math
\mathrm{vol}U(n)=\prod_{k=1}^{n}\mathrm{vol}(S^{2k-1})=\prod_{k=1}^{n}\frac{2\pi^k}{(k-1)!},
```

with $`\mathrm{vol}U(0)=1`$. It is the total mass of $`U(n)`$ for the Haar measure compatible with the fibrations $`U(k-1)\to U(k)\to S^{2k-1}`$, $`g\mapsto ge_k`$, $`1\le k\le n`$, when each sphere carries its surface measure. Here $`e_k`$ is the last standard basis vector of $`\mathbb C^k`$. It is the case $`G=U(n)`$ of Macdonald's formula, which expresses the volume of a compact connected Lie group as a product of volumes of odd-dimensional spheres $`S^{2d-1}`$ indexed by its degrees $`d`$; the degrees of $`U(n)`$ are $`1,2,\dots,n`$.
