---
type: theorem
title: "Galois invariants of the Tate twists of C (Tate's theorem)"
status: draft
source:
  kind: paper
  paper_id: tate_p_divisible_groups
  location: "§3.3, Theorem 1 and Theorem 2, p. 176 (PDF p. 19); setting at the start of §3, p. 170 (PDF p. 13); Thm 2 applied to the inverse cyclotomic character in the proof of Theorem 3, p. 179 (PDF p. 22)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a field of characteristic $`0`$, complete for a discrete valuation, with perfect residue field of characteristic $`p>0`$; for example a finite extension of $`\mathbb Q_p`$. Let $`\overline K`$ be an algebraic closure of $`K`$, let $`C`$ be the completion of $`\overline K`$ (for $`K`$ finite over $`\mathbb Q_p`$, $`C=\mathbb C_p`$), and let $`G_K=\mathrm{Gal}(\overline K/K)`$, which acts continuously on $`C`$. Let $`\chi\colon G_K\to\mathbb Z_p^\times`$ be the $`p`$-adic cyclotomic character. For $`k\in\mathbb Z`$ let $`C(k)`$ be $`C`$ with the twisted action $`g\cdot x=\chi(g)^k\,g(x)`$. Then
```math
C^{G_K}=K,\qquad C(k)^{G_K}=0\quad\text{for every }k\ne0.
```
