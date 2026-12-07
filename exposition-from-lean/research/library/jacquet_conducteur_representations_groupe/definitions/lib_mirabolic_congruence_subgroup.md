---
type: definition
title: "Mirabolic congruence subgroup $K_1(\\mathfrak p^m)$ of $\\mathrm{GL}_n(\\mathcal O)$"
status: draft
source:
  kind: paper
  paper_id: jacquet_conducteur_representations_groupe
  location: "Théorème (5.1)(ii), §5, p. 211 (PDF p. 14); notation (1.2), p. 200 (PDF p. 3)"
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a nonarchimedean local field with ring of integers $`\mathcal O`$ and maximal ideal $`\mathfrak p`$, let $`n\ge1`$, and let $`m\ge0`$ be an integer. The mirabolic congruence subgroup of level $`\mathfrak p^m`$ is
```math
K_1(\mathfrak p^m)=\bigl\{g\in\mathrm{GL}_n(\mathcal O):\ (g_{n1},g_{n2},\ldots,g_{nn})\equiv(0,\ldots,0,1)\pmod{\mathfrak p^m}\bigr\},
```
the group of matrices in $`\mathrm{GL}_n(\mathcal O)`$ whose last row is congruent to $`(0,\ldots,0,1)`$ modulo $`\mathfrak p^m`$; equivalently, the preimage under reduction $`\mathrm{GL}_n(\mathcal O)\to\mathrm{GL}_n(\mathcal O/\mathfrak p^m)`$ of the mirabolic subgroup fixing the last standard row vector $`e_n`$ under right multiplication. Thus $`K_1(\mathfrak p^0)=\mathrm{GL}_n(\mathcal O)`$, and $`K_1(\mathfrak p^m)`$ is an open compact subgroup of $`\mathrm{GL}_n(F)`$. Some authors use the transposed group, defined by the condition that the last column be congruent to $`(0,\ldots,0,1)^{\mathsf T}`$ modulo $`\mathfrak p^m`$; the two groups are exchanged by $`g\mapsto({}^{t}g)^{-1}`$.
