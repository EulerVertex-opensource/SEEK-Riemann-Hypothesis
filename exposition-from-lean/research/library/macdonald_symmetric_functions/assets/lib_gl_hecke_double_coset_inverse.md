---
type: theorem
title: "Inverse of the double coset $K\\varpi^{(i)}K$ in $\\mathrm{GL}_N$"
status: draft
source:
  kind: textbook
  paper_id: macdonald_symmetric_functions
  location: "Ch. V, \u00a72, (2.2), p. 294, and (2.5), p. 295; the inversion identity itself follows from these in one line and is not stated in the source"
depends_on: []
uses_definitions: [lib_gl_hecke_polynomial]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a non-archimedean local field with ring of integers $`\mathcal O`$ and uniformizer $`\varpi`$, let $`N\ge1`$, $`G=\mathrm{GL}_N(F)`$, $`K=\mathrm{GL}_N(\mathcal O)`$, and for $`0\le j\le N`$ let $`\varpi^{(j)}=\mathrm{diag}(\varpi,\dots,\varpi,1,\dots,1)`$ with $`j`$ entries equal to $`\varpi`$. Then for $`0\le i\le N`$,
```math
\bigl(K\varpi^{(i)}K\bigr)^{-1}=\varpi^{-1}\,K\varpi^{(N-i)}K,
```
where $`\varpi^{-1}`$ denotes the central element $`\varpi^{-1}I_N`$.

Consequently, let $`\pi`$ be a representation of $`G`$ on a module $`W`$ over a commutative ring, let $`v\in W`$ be fixed by $`K`$, and let $`T_j`$ act on $`v`$ by $`\pi(T_j)v=\sum_{gK\subseteq K\varpi^{(j)}K}\pi(g)v`$. Then
```math
\pi(\varpi I_N)\sum_{gK\subseteq (K\varpi^{(i)}K)^{-1}}\pi(g)v=\pi(T_{N-i})v .
```
In terms of the involution $`f\mapsto f^\vee`$, $`f^\vee(g)=f(g^{-1})`$, of the spherical Hecke algebra, $`T_i^\vee=\mathbf 1_{\varpi^{-1}K}*T_{N-i}`$, where $`T_j=\mathbf 1_{K\varpi^{(j)}K}`$ and convolution is taken with respect to the Haar measure on $`G`$ giving $`K`$ volume $`1`$.
