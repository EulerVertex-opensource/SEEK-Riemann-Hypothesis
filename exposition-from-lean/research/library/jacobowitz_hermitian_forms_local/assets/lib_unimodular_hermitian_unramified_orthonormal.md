---
type: theorem
title: "Unimodular Hermitian lattices over an unramified quadratic extension have orthonormal bases"
status: draft
source:
  kind: paper
  paper_id: jacobowitz_hermitian_forms_local
  location: "§7 (The unramified case), paragraph before Theorem 7.1, p. 453 (PDF p. 14); uses Proposition 4.4 c), p. 448 (PDF p. 9)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a nonarchimedean local field of characteristic $`0`$, let $`E/F`$ be an unramified quadratic field extension with nontrivial automorphism $`x\mapsto\bar x`$, and let $`\mathcal O_E`$ be the ring of integers of $`E`$. Let $`L`$ be a free $`\mathcal O_E`$-module of finite rank $`n`$ with a Hermitian form $`h\colon L\times L\to E`$ (sesquilinear with $`h(y,x)=\overline{h(x,y)}`$) taking values in $`\mathcal O_E`$, and suppose $`L`$ is unimodular: the Gram matrix $`(h(e_i,e_j))`$ of some, hence every, $`\mathcal O_E`$-basis $`(e_i)`$ of $`L`$ is invertible over $`\mathcal O_E`$. Then $`L`$ has an orthonormal basis, that is, an $`\mathcal O_E`$-basis $`f_1,\dots,f_n`$ with
```math
h(f_i,f_j)=\delta_{ij}\qquad(1\le i,j\le n).
```
This holds for every residue characteristic, including $`2`$.
