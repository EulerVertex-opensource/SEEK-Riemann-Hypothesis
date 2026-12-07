---
type: theorem
title: "Cosets in a basic spherical double coset of $\\mathrm{GL}_n$ and lattices"
status: draft
source:
  kind: textbook
  paper_id: macdonald_symmetric_functions
  location: "Ch. V §2: (2.2), p. 294 (PDF p. 305); proof of (2.6), p. 296 (PDF p. 307); measure of Kπ^{(1^r)}K, p. 297 (PDF p. 308)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a non-archimedean local field with ring of integers $`\mathcal O`$, uniformizer $`\varpi`$, normalized valuation $`v`$, and residue field $`k=\mathcal O/\varpi\mathcal O`$ with $`q`$ elements. Let $`n\ge1`$, $`G=\mathrm{GL}_n(F)`$ and $`K=\mathrm{GL}_n(\mathcal O)`$. For $`0\le j\le n`$ let $`\varpi^{(j)}=\mathrm{diag}(\varpi,\dots,\varpi,1,\dots,1)`$, with $`j`$ entries equal to $`\varpi`$. Then:

1. The double coset $`K\varpi^{(j)}K`$ consists of the $`g\in G`$ such that $`g`$ and $`\varpi g^{-1}`$ have entries in $`\mathcal O`$ and $`v(\det g)=j`$.
2. The map $`gK\mapsto g\mathcal O^n`$ is a bijection from the set of left cosets $`gK`$ contained in $`K\varpi^{(j)}K`$ onto the set of $`\mathcal O`$-lattices $`L`$ with $`\varpi\mathcal O^n\subseteq L\subseteq\mathcal O^n`$ and $`\dim_k(\mathcal O^n/L)=j`$.
3. The map $`L\mapsto L/\varpi\mathcal O^n`$ is a bijection from these lattices onto the set of $`(n-j)`$-dimensional $`k`$-subspaces of $`k^n`$.

In particular $`K\varpi^{(j)}K`$ is the disjoint union of $`\binom nj_q`$ left cosets $`gK`$, where $`\binom nj_q`$ is the number of $`j`$-dimensional subspaces of $`k^n`$.
