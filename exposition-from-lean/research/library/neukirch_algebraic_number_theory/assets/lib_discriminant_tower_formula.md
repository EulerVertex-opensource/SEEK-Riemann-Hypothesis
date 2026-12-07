---
type: theorem
title: "Discriminant of a tower of number fields"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. III, Cor. (2.10), p. 202 (PDF p. 216); discriminant ideal Def. (2.8) and the remark after it, p. 201 (PDF p. 215); ideal norm and Prop. (1.6)(iii), p. 187 (PDF p. 201)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`k\subseteq K\subseteq L`$ be number fields, and for a finite extension $`M/N`$ of number fields let $`\mathfrak d_{M/N}\subseteq\mathcal O_N`$ be its relative discriminant ideal and $`N_{M/N}`$ the ideal norm from $`M`$ to $`N`$. Then

```math
\mathfrak d_{L/k}=\mathfrak d_{K/k}^{[L:K]}\,N_{K/k}(\mathfrak d_{L/K}).
```

In particular, for $`k=\mathbb Q`$, where $`\mathfrak d_{M/\mathbb Q}=d_M\mathbb Z`$ for the discriminant $`d_M\in\mathbb Z`$ of $`M`$,

```math
|d_L|=|d_K|^{[L:K]}\,\mathfrak N(\mathfrak d_{L/K}),
```

with $`\mathfrak N`$ the absolute norm of an ideal of $`\mathcal O_K`$.
