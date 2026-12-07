---
type: theorem
title: "Valuation rings are elementary divisor rings"
status: draft
source:
  kind: paper
  paper_id: kaplansky_elementary_divisors_modules
  location: "§10 (Valuation rings), Definition p. 479 (PDF p. 16) and the statement 'a valuation ring is an elementary divisor ring', p. 480 (PDF p. 17); definitions of unimodular / diagonal reduction / elementary divisor ring: §2, p. 465 (PDF p. 2)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`V`$ be a commutative valuation ring, that is an integral domain such that for all $`a,b\in V`$ either $`a\mid b`$ or $`b\mid a`$. Then $`V`$ is an elementary divisor ring: for every $`m\times n`$ matrix $`A`$ over $`V`$ there are $`P\in\mathrm{GL}_m(V)`$ and $`Q\in\mathrm{GL}_n(V)`$ such that $`PAQ`$ is diagonal, with diagonal entries $`d_1,d_2,\dots`$ satisfying $`d_1\mid d_2\mid\cdots`$.
