---
type: definition
title: "Spherical Hecke operators $T_j$ and the Hecke polynomial of $\\mathrm{GL}_N$"
status: draft
source:
  kind: textbook
  paper_id: shimura_arithmetic_automorphic_functions
  location: "Theorem 3.21 (Tamagawa), §3.2, p. 61 (PDF p. 76); local-field version Remark 3.25, pp. 64-65 (PDF pp. 79-80); T(a_1,...,a_n) defined p. 57 (PDF p. 72); Prop. 3.1, p. 51 (PDF p. 66)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a non-archimedean local field with ring of integers $`\mathcal O`$, uniformizer $`\varpi`$ and residue field of cardinality $`q`$. Let $`N\ge1`$, $`G=\mathrm{GL}_N(F)`$ and $`K=\mathrm{GL}_N(\mathcal O)`$. For $`0\le j\le N`$ put
```math
\varpi^{(j)}=\mathrm{diag}(\underbrace{\varpi,\dots,\varpi}_{j},\underbrace{1,\dots,1}_{N-j}).
```
The double coset $`K\varpi^{(j)}K`$ does not depend on the choice of $`\varpi`$; it is the set of $`g\in G`$ such that $`g`$ and $`\varpi g^{-1}`$ have entries in $`\mathcal O`$ and $`\det g`$ has valuation $`j`$. It is a finite union of left cosets $`gK`$. The spherical Hecke operator $`T_j`$ is the characteristic function of $`K\varpi^{(j)}K`$, viewed as an element of the Hecke algebra $`\mathcal H(G,K)`$ of compactly supported bi-$`K`$-invariant functions, with convolution for the Haar measure giving $`K`$ volume $`1`$; thus $`T_0=\mathbf 1_K`$ is the unit. On a representation $`\pi`$ of $`G`$ on a module $`W`$ over a commutative ring, $`T_j`$ acts on $`K`$-fixed vectors $`v`$ by
```math
\pi(T_j)v=\sum_{gK\subseteq K\varpi^{(j)}K}\pi(g)v .
```
The Hecke polynomial of $`\mathrm{GL}_N`$ at $`F`$ is
```math
P(X)=\sum_{j=0}^{N}(-1)^j\,q^{j(j-1)/2}\,T_j\,X^{N-j}\in\mathcal H(G,K)[X],
```
so that $`P(X)=X^N-T_1X^{N-1}+qT_2X^{N-2}-\cdots+(-1)^Nq^{N(N-1)/2}T_N`$. Its reverse $`X^NP(1/X)=\sum_{j=0}^N(-1)^jq^{j(j-1)/2}T_jX^j`$ is the denominator in Tamagawa's rationality theorem for the generating series of the Hecke operators of $`\mathrm{GL}_N`$.
