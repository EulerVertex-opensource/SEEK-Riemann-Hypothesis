---
type: theorem
title: "KAK decomposition of a linear connected reductive group"
status: draft
source:
  kind: textbook
  paper_id: knapp_lie_groups_beyond
  location: "Theorem 7.39 (KAK decomposition), §VII.3, p. 459 (PDF p. 477), with the existence argument at the start of §VII.3, p. 458 (PDF p. 476); the node's group is a reductive group by Example 2 of §VII.2, p. 447 (PDF p. 465) [2nd edition]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G\subseteq\mathrm{GL}_n(\mathbb C)`$ be a linear connected reductive group: a closed connected subgroup stable under conjugate transpose $`g\mapsto g^*`$. Let $`\mathfrak g`$ be its Lie algebra, $`K=G\cap U(n)`$, $`\mathfrak p=\{X\in\mathfrak g:X^*=X\}`$, let $`\mathfrak a\subseteq\mathfrak p`$ be a maximal abelian subspace, and let $`A=\exp\mathfrak a`$. Then
```math
G=KAK,
```
that is every $`g\in G`$ can be written $`g=k_1ak_2`$ with $`k_1,k_2\in K`$ and $`a\in A`$. For example, for $`G=U(m,1)`$, the unitary group of a Hermitian form of signature $`(m,1)`$ on $`\mathbb C^{m+1}`$, one has $`K=U(m)\times U(1)`$ (in a basis adapted to the signature) and $`\dim\mathfrak a=1`$.
