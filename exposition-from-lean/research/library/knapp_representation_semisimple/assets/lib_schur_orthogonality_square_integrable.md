---
type: theorem
title: "Schur orthogonality for square-integrable representations"
status: draft
source:
  kind: textbook
  paper_id: knapp_representation_semisimple
  location: "Proposition 9.6 and formula (9.4), Ch. IX §3, p. 284 (PDF p. 304)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`G`$ be a unimodular locally compact group with Haar measure $`dg`$, and let $`\pi`$ be an irreducible unitary representation of $`G`$ on a Hilbert space $`V`$. Suppose that some nonzero matrix coefficient $`g\mapsto(\pi(g)u,v)`$ lies in $`L^2(G)`$. Then every matrix coefficient of $`\pi`$ lies in $`L^2(G)`$, and there is a real number $`d_\pi>0`$, the formal degree of $`\pi`$, depending on the normalization of $`dg`$, such that for all $`u_1,v_1,u_2,v_2\in V`$

```math
\int_G(\pi(g)u_1,v_1)\,\overline{(\pi(g)u_2,v_2)}\,dg=d_\pi^{-1}\,(u_1,u_2)\,\overline{(v_1,v_2)}.
```
