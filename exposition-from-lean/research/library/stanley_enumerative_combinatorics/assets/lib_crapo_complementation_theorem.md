---
type: theorem
title: "Crapo's complementation theorem"
status: draft
source:
  kind: textbook
  paper_id: stanley_enumerative_combinatorics
  location: "Chapter 3, Exercise 92 (rated [3–]), p. 427 (PDF p. 427); solution with references p. 489 (PDF p. 489); 'complemented' defined in §3.3, p. 287 (PDF p. 287); zeta function defined in §3.6, p. 300 (PDF p. 300) [numbering of the 2011 draft of the 2nd edition]"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L`$ be a finite lattice with least element $`\hat0`$, greatest element $`\hat1`$ and Möbius function $`\mu`$. For $`x\in L`$ let $`x^\perp`$ be the set of complements of $`x`$, the elements $`y\in L`$ with $`x\wedge y=\hat0`$ and $`x\vee y=\hat1`$. Then for every $`x\in L`$

```math
\mu(\hat0,\hat1)=\sum_{\substack{y,z\in x^\perp\\ y\le z}}\mu(\hat0,y)\,\mu(z,\hat1).
```

In particular, if some $`x\in L`$ has no complement then $`\mu(\hat0,\hat1)=0`$; equivalently, if $`\mu(\hat0,\hat1)\ne0`$ then $`L`$ is complemented.
