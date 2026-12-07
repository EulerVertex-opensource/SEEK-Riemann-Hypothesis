---
type: theorem
title: "Schur modules are irreducible for the general linear and unitary groups"
status: draft
source:
  kind: textbook
  paper_id: fulton_harris_representation_theory
  location: "Lecture 6, §6.1: definition p. 76, Theorem 6.3 pp. 77-78, non-isomorphism remark p. 78 (PDF pp. 91-93); unitary trick, §9.3, pp. 129-130 (PDF pp. 143-144)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V=\mathbb C^n`$, let $`d\ge0`$, and let $`\lambda=(\lambda_1\ge\lambda_2\ge\dots\ge\lambda_k>0)`$ be a partition of $`d`$. Let $`\mathbb S_\lambda V=c_\lambda\cdot V^{\otimes d}`$ be the Schur module, the image of the Young symmetrizer $`c_\lambda\in\mathbb C[\mathfrak S_d]`$ acting on $`V^{\otimes d}`$ by permuting the factors, with $`\mathrm{GL}(V)`$ acting diagonally. Then $`\mathbb S_\lambda V=0`$ if $`k>n`$, and if $`k\le n`$ then $`\mathbb S_\lambda V`$ is an irreducible representation of $`\mathrm{GL}_n(\mathbb C)`$; partitions $`\lambda\ne\mu`$ with at most $`n`$ parts give non-isomorphic representations. Since $`U(n)`$ is Zariski dense in $`\mathrm{GL}_n(\mathbb C)`$ (Weyl's unitary trick), the restriction of $`\mathbb S_\lambda V`$ to $`U(n)`$ is still irreducible. In particular every nonzero vector of $`\mathbb S_\lambda V`$ is cyclic for $`U(n)`$, and, by Schur's lemma, every endomorphism of $`\mathbb S_\lambda V`$ commuting with $`U(n)`$ is a scalar.
