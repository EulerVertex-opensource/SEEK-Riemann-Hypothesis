---
type: theorem
title: "Ramified primes divide the discriminant"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. III, Cor. (2.12), p. 202 (PDF p. 216); finiteness also Ch. I, Prop. (8.4), p. 49 (PDF p. 65); 'ramified' defined Ch. I, p. 49 (PDF p. 65)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite extension of number fields with relative discriminant ideal $`\mathfrak d_{L/K}\subseteq\mathcal O_K`$. A nonzero prime ideal $`\mathfrak p`$ of $`\mathcal O_K`$ is ramified in $`L`$ (some prime of $`\mathcal O_L`$ above $`\mathfrak p`$ has ramification index $`>1`$) if and only if $`\mathfrak p\mid\mathfrak d_{L/K}`$. In particular only finitely many primes of $`K`$ ramify in $`L`$.
