---
type: theorem
title: "Functional equation of the Dirichlet L-function of a primitive character"
status: draft
source:
  kind: textbook
  paper_id: davenport_multiplicative_number_theory
  location: "§9, (1) p. 65, (5) p. 66, (8) p. 69, (11)–(14) p. 71 (PDF pp. 76, 77, 80, 82); entire: pp. 69–70 (PDF 80–81), §12 (12)–(13) p. 82 (PDF 93); q = 1: §8, p. 59 and (7) p. 62 (PDF 70, 73)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\chi`$ be a primitive Dirichlet character modulo $`q\ge1`$ (for $`q=1`$, $`\chi=1`$ and $`L(s,\chi)=\zeta(s)`$). Put $`a=0`$ if $`\chi(-1)=1`$ and $`a=1`$ if $`\chi(-1)=-1`$, let
```math
\tau(\chi)=\sum_{n=1}^{q}\chi(n)e^{2\pi i n/q}
```
be the Gauss sum, so that $`|\tau(\chi)|=q^{1/2}`$, and define
```math
\xi(s,\chi)=\left(\frac q\pi\right)^{(s+a)/2}\Gamma\!\left(\frac{s+a}2\right)L(s,\chi).
```
Then, as meromorphic functions of $`s\in\mathbb C`$,
```math
\xi(1-s,\overline\chi)=\frac{i^a q^{1/2}}{\tau(\chi)}\,\xi(s,\chi).
```
If $`q>1`$, $`\xi(s,\chi)`$ is entire; for $`q=1`$ its only poles are simple poles at $`s=0`$ and $`s=1`$.
