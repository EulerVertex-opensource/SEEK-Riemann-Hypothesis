---
type: definition
title: "Iwahori and pro-$`p`$ Iwahori subgroups of $`\\mathrm{GL}_n`$"
status: draft
source:
  kind: paper
  paper_id: iwahori_bruhat_decomposition
  location: "Iwahori subgroup B: §2.1, p. 27 (PDF p. 24); SL(2) case §2.2, p. 28 (PDF p. 25); B as inverse image of a Borel subgroup: Proposition 2.4 and its proof, p. 29-31 (PDF p. 26-28), Theorem 2.5, p. 31 (PDF p. 28). The pro-p Iwahori I(1) is not defined in the source."
depends_on: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`F`$ be a field with a discrete valuation, valuation ring $`\mathcal O`$, maximal ideal $`\mathfrak p`$ and residue field $`k=\mathcal O/\mathfrak p`$, and let $`n\ge1`$. Let $`K=\mathrm{GL}_n(\mathcal O)`$, the matrices $`g`$ with $`g`$ and $`g^{-1}`$ both having entries in $`\mathcal O`$, and let $`r\colon K\to\mathrm{GL}_n(k)`$ be entrywise reduction modulo $`\mathfrak p`$.

The (standard) Iwahori subgroup $`I\subseteq\mathrm{GL}_n(F)`$ is the inverse image under $`r`$ of the subgroup of upper triangular matrices in $`\mathrm{GL}_n(k)`$:

```math
I=\{g\in K:\ g_{ij}\in\mathfrak p\ \text{for all}\ i>j\}.
```

The pro-unipotent radical $`I(1)`$ of $`I`$ is the inverse image under $`r`$ of the upper unitriangular subgroup:

```math
I(1)=\{g\in K:\ g_{ij}\in\mathfrak p\ \text{for all}\ i>j,\ \ g_{ii}-1\in\mathfrak p\ \text{for all}\ i\}.
```

Both are subgroups of $`\mathrm{GL}_n(F)`$, and $`I(1)`$ is normal in $`I`$.
