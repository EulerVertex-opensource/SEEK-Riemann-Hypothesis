---
type: theorem
title: "Borel-Weyl-Iwahori decomposition of GL(n)"
status: draft
source:
  kind: paper
  paper_id: iwahori_bruhat_decomposition
  location: "Item 1 (Iwasawa): Proposition 2.33, p. 42 (PDF p. 39), SL(2) case Proposition 2.3, p. 29 (PDF p. 26); related decompositions: Proposition 2.4, p. 29 (PDF p. 26), Theorem 2.16, p. 36 (PDF p. 33), Corollary 2.35 (i), p. 43 (PDF p. 40). Item 2 (G = ⊔_{w∈W} B w I) and item 3 (I = T(O) I(1)) are not stated; GL_n is not treated."
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field with a discrete valuation, with valuation ring $`\mathcal O`$, maximal ideal $`\mathfrak p`$ and residue field $`k=\mathcal O/\mathfrak p`$, and let $`n\ge1`$. Put $`G=\mathrm{GL}_n(F)`$ and $`K=\mathrm{GL}_n(\mathcal O)`$, let $`B\subseteq G`$ be the subgroup of invertible upper triangular matrices, $`T`$ the diagonal subgroup with $`T(\mathcal O)=T\cap K`$, and $`W\subseteq G`$ the group of permutation matrices. Let $`I\subseteq K`$ be the Iwahori subgroup, consisting of the $`g\in K`$ whose reduction modulo $`\mathfrak p`$ is upper triangular, and $`I(1)\subseteq I`$ the pro-unipotent radical, consisting of the $`g\in K`$ whose reduction modulo $`\mathfrak p`$ is upper unitriangular. Then:

1. (Iwasawa decomposition.) $`G=BK`$.

2. (Bruhat decomposition relative to $`B`$ and $`I`$.) $`G`$ is the disjoint union

   $`\displaystyle G=\bigsqcup_{w\in W}B\,w\,I.`$

3. $`I(1)`$ is a normal subgroup of $`I`$ and $`I=T(\mathcal O)\,I(1)=I(1)\,T(\mathcal O)`$.
