---
type: theorem
title: "Semisimple modules in characteristic zero are determined by their characters"
status: draft
source:
  kind: textbook
  paper_id: curtis_representation_theory
  location: "Corollary (30.14), §30, p. 214 (PDF p. 225); uses Theorem (30.12), p. 213 (PDF p. 224); setting p. 209 (PDF p. 220)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k`$ be a field of characteristic $`0`$, let $`A`$ be a $`k`$-algebra, and let $`M`$ and $`N`$ be semisimple left $`A`$-modules that are finite-dimensional over $`k`$. If
```math
\mathrm{Tr}_k(a\mid M)=\mathrm{Tr}_k(a\mid N)\qquad\text{for every }a\in A,
```
then $`M\cong N`$ as $`A`$-modules. Applied to the group algebra $`A=k[G]`$ of a group $`G`$: two finite-dimensional semisimple representations $`r_1,r_2`$ of $`G`$ over $`k`$ with $`\mathrm{tr}r_1(g)=\mathrm{tr}r_2(g)`$ for all $`g\in G`$ are equivalent, that is, there is an invertible $`k`$-linear map $`P`$ with $`r_1(g)P=Pr_2(g)`$ for all $`g\in G`$.
