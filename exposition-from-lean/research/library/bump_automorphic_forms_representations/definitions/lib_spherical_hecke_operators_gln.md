---
type: definition
title: "Spherical Hecke operators $T_j$ of $\\mathrm{GL}_n$ over a nonarchimedean local field"
status: draft
source:
  kind: textbook
  paper_id: bump_automorphic_forms_representations
  location: "GL(2) only: §4.6, Prop. 4.6.2, p. 491 (PDF p. 505), T(𝔭), R(𝔭) and (6.4), p. 494 (PDF p. 508); action π(φ), (2.9), §4.2, p. 429 (PDF p. 443); GL(n) remarks p. 490 (PDF p. 504) and p. 320 (PDF p. 334)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a nonarchimedean local field with ring of integers $`\mathcal O`$, uniformizer $`\varpi`$ and normalized additive valuation $`\mathrm{ord}`$, let $`n\ge1`$, let $`G=\mathrm{GL}_n(F)`$, and let $`K=\mathrm{GL}_n(\mathcal O)`$ be its maximal compact subgroup. For $`0\le j\le n`$ put
```math
\varpi^{(j)}=\mathrm{diag}(\underbrace{\varpi,\ldots,\varpi}_{j},\underbrace{1,\ldots,1}_{n-j}).
```
The basic double coset of level $`j`$ is $`K\varpi^{(j)}K\subseteq G`$. By the elementary divisor theorem (Cartan decomposition $`G=\bigsqcup_\lambda K\varpi^\lambda K`$, where $`\lambda=(\lambda_1,\ldots,\lambda_n)`$ ranges over integer tuples with $`\lambda_1\ge\cdots\ge\lambda_n`$ and $`\varpi^\lambda=\mathrm{diag}(\varpi^{\lambda_1},\ldots,\varpi^{\lambda_n})`$), it consists exactly of the $`g\in G`$ such that $`g\in M_n(\mathcal O)`$, $`\varpi g^{-1}\in M_n(\mathcal O)`$, and $`\mathrm{ord}(\det g)=j`$; for $`j>n`$ the same three conditions define the empty set. Each $`K\varpi^{(j)}K`$ is a finite disjoint union of left cosets $`gK`$.

The $`j`$-th spherical Hecke operator $`T_j`$ is the characteristic function of $`K\varpi^{(j)}K`$, an element of the spherical Hecke algebra $`\mathcal H(G,K)`$ of compactly supported bi-$`K`$-invariant functions on $`G`$ under convolution, with Haar measure normalized so that $`K`$ has volume $`1`$. If $`(\pi,V)`$ is a smooth representation of $`G`$, then $`T_j`$ acts on the space $`V^K`$ of $`K`$-fixed vectors by
```math
\pi(T_j)v=\int_G \mathbf 1_{K\varpi^{(j)}K}(g)\,\pi(g)v\,dg=\sum_{gK\subseteq K\varpi^{(j)}K}\pi(g)v,\qquad v\in V^K,
```
the sum running over the finitely many left cosets $`gK`$ contained in $`K\varpi^{(j)}K`$; it does not depend on the choice of coset representatives.
