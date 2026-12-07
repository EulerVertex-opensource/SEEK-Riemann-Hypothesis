---
type: theorem
title: "Fitting ideals commute with base change"
status: draft
source:
  kind: textbook
  paper_id: eisenbud_commutative_algebra
  location: "Corollary 20.5, §20.2, p. 498 (PDF p. 501); standing Noetherian hypothesis, Ch. 20 opening, p. 493 (PDF p. 496); Exercise 20.5, p. 516 (PDF p. 519)"
depends_on: []
uses_definitions: [lib_fitting_ideal]
tags: [grh-lean, cited-standard]
---

## Statement

Let $`R\to S`$ be a homomorphism of commutative rings and $`M`$ a finitely generated $`R`$-module. For every $`j\ge0`$,

```math
\mathrm{Fitt}_j(M\otimes_RS)=\mathrm{Fitt}_j(M)\,S
```

as ideals of $`S`$. In particular, for an ideal $`I\subseteq R`$, taking $`S=R/I`$ gives $`\mathrm{Fitt}^{R/I}_j(M/IM)=(\mathrm{Fitt}_j(M)+I)/I`$; since the image in $`R/I`$ of the $`R`$-ideal $`\mathrm{Fitt}^R_j(M/IM)`$ is $`\mathrm{Fitt}^{R/I}_j(M/IM)`$, this yields

```math
\mathrm{Fitt}^R_j(M/IM)+I=\mathrm{Fitt}^R_j(M)+I .
```
