---
type: theorem
title: "Ax–Sen–Tate theorem"
status: draft
source:
  kind: paper
  paper_id: ax_zeros_polynomials
  location: "THEOREM (unnumbered), introduction, p. 417 (PDF p. 1); proof §3 'Proof of the Theorem', pp. 425-426 (PDF pp. 9-10), using Propositions 1, 2, 2' (pp. 422-425)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`\overline{\mathbb Q}_p`$ be an algebraic closure of $`\mathbb Q_p`$, let $`\mathbb C_p`$ be its completion, and let $`G=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ act on $`\mathbb C_p`$ by continuity. For every closed subgroup $`H\le G`$, the field of invariants

```math
\mathbb C_p^H=\{x\in\mathbb C_p:\sigma x=x\text{ for all }\sigma\in H\}
```

is the topological closure in $`\mathbb C_p`$ of the fixed field $`\overline{\mathbb Q}_p^H`$. In particular, if $`H`$ is open in $`G`$, then $`\overline{\mathbb Q}_p^H`$ is a finite extension of $`\mathbb Q_p`$, hence complete, and $`\mathbb C_p^H=\overline{\mathbb Q}_p^H`$.
