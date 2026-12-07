---
type: theorem
title: "Dirichlet's S-unit theorem"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VI, Prop. (1.1), p. 358 (PDF p. 370), with the definition of S-units on the same page; normalized absolute values |·|_𝔭: Ch. III, §1, p. 184 (PDF p. 198); the structure μ(K) × ℤ^{#S-1}: Ch. I, Cor. (11.7), p. 71 (PDF p. 87), and Ch. VI, proof of (4.1), p. 380 (PDF p. 392)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`K`$ be a number field and $`S`$ a finite set of places of $`K`$ containing the archimedean places. Use the [normalized absolute values](lib_product_formula.md) at all places. Let $`\mathcal O_{K,S}^\times=\{a\in K^\times:|a|_v=1\text{ for all }v\notin S\}`$ be the group of $`S`$-units and $`\mu(K)`$ the group of roots of unity in $`K`$. Then the homomorphism

```math
\lambda\colon\mathcal O_{K,S}^\times\to\mathbb R^{S},\qquad a\mapsto(\log|a|_v)_{v\in S},
```

has kernel $`\mu(K)`$, and its image is a complete lattice in the hyperplane $`\{x\in\mathbb R^S:\sum_{v\in S}x_v=0\}`$. Consequently $`\mathcal O_{K,S}^\times\cong\mu(K)\times\mathbb Z^{\#S-1}`$.
