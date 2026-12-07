---
type: theorem
title: "Invariant vectors and orthogonality of characters for a compact group"
status: draft
source:
  kind: textbook
  paper_id: brocker_representations_compact_lie
  location: "Ch. II, (4.1), p. 77 (PDF p. 87); Thm (4.11), p. 81 (PDF p. 91); Thm (4.6), p. 79 (PDF p. 89); scope remark before (1.7), p. 68 (PDF p. 78)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a compact Hausdorff group with Haar measure $`dg`$ of total mass $`1`$. For a continuous representation $`(\pi,V)`$ of $`G`$ on a finite-dimensional complex vector space let $`\chi_\pi(g)=\mathrm{tr}\pi(g)`$ be its character and $`V^G`$ the subspace of $`G`$-fixed vectors. Then:
1. the operator $`\int_G\pi(g)\,dg`$ is a projection of $`V`$ onto $`V^G`$, so that $`\int_G\chi_\pi(g)\,dg=\dim V^G`$;
2. if $`\pi`$ and $`\sigma`$ are irreducible, then

   $`\displaystyle \int_G\chi_\pi(g)\,\overline{\chi_\sigma(g)}\,dg=\begin{cases}1,&\pi\cong\sigma,\\0,&\pi\not\cong\sigma.\end{cases}`$

   In particular, if $`\pi`$ is irreducible, then $`\int_G\overline{\chi_\pi(g)}\,dg`$ equals $`1`$ when $`\pi`$ is the trivial representation and $`0`$ otherwise, and if $`\pi`$ is irreducible and nontrivial then $`\int_G\langle\pi(g)u,v\rangle\,dg=0`$ for all $`u,v\in V`$ and every $`G`$-invariant inner product on $`V`$.
