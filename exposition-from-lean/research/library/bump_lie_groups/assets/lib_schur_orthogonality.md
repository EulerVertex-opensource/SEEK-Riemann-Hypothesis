---
type: theorem
title: "Schur orthogonality relations for a compact group"
status: draft
source:
  kind: textbook
  paper_id: bump_lie_groups
  location: "Thm 2.4, Ch. 2, p. 13 (PDF p. 25) with Prop. 2.9, pp. 15–16 (PDF pp. 27–28); conventions p. 8 (PDF p. 20), Haar normalization p. 11 (PDF p. 23)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a compact Hausdorff group with Haar measure $`dg`$ of total mass $`1`$, and let $`(\pi,V)`$ be an irreducible continuous representation of $`K`$ on a finite-dimensional complex vector space $`V`$ with a $`K`$-invariant inner product $`\langle\cdot,\cdot\rangle`$, linear in the first argument. Then for all $`u_1,v_1,u_2,v_2\in V`$,
```math
\int_K\langle\pi(g)u_1,v_1\rangle\,\overline{\langle\pi(g)u_2,v_2\rangle}\,dg=\frac{1}{\dim V}\,\langle u_1,u_2\rangle\,\overline{\langle v_1,v_2\rangle}.
```
In particular $`\int_K|\langle\pi(g)v,v\rangle|^2\,dg=\|v\|^4/\dim V`$ for every $`v\in V`$.
