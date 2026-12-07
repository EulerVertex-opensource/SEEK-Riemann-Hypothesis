---
type: theorem
title: "Roots of an irreducible polynomial over a finite field"
status: draft
source:
  kind: textbook
  paper_id: lidl_finite_fields
  location: "Ch. 2 §2, Theorem 2.14 and Corollary 2.15, p. 52 (PDF p. 66)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\mathbb F_q`$ be a finite field with $`q`$ elements and let $`f\in\mathbb F_q[x]`$ be irreducible of degree $`m`$. Then $`f`$ has a root $`\alpha`$ in $`\mathbb F_{q^m}`$. All roots of $`f`$ are simple, they are the $`m`$ distinct elements

```math
\alpha,\ \alpha^{q},\ \alpha^{q^2},\ \dots,\ \alpha^{q^{m-1}}
```

of $`\mathbb F_{q^m}`$, and $`\mathbb F_{q^m}`$ is the splitting field of $`f`$ over $`\mathbb F_q`$. Consequently, if $`f`$ has a root $`\beta`$ in an extension field $`K`$ of $`\mathbb F_q`$, then the roots of $`f`$ in $`K`$ are exactly $`\beta,\beta^q,\dots,\beta^{q^{m-1}}`$.
