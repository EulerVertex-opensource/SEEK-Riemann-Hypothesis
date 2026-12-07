---
type: theorem
title: "Chebotarev density theorem"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. VII, Thm. (13.4), §13, p. 545 (PDF p. 556), proof p. 545-546 (PDF p. 556-557); Dirichlet density: Def. (13.1), p. 542 (PDF p. 553) and p. 543 (PDF p. 554); Frobenius automorphism: Ch. VI §7, p. 406 (PDF p. 418) and Ch. I §9, Exercise 2, p. 58 (PDF p. 74)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a finite Galois extension of number fields with Galois group $`G`$. For a prime $`\mathfrak P`$ of $`L`$ unramified over $`\mathfrak p=\mathfrak P\cap\mathcal O_K`$, let $`\varphi_{\mathfrak P}\in G`$ be its Frobenius automorphism, the unique element of the decomposition group of $`\mathfrak P`$ with $`\varphi_{\mathfrak P}(x)\equiv x^{\mathfrak N(\mathfrak p)}\pmod{\mathfrak P}`$ for all $`x\in\mathcal O_L`$. Let $`\sigma\in G`$ and let $`C`$ be its conjugacy class. Then the set of primes $`\mathfrak p`$ of $`K`$, unramified in $`L`$, for which $`\varphi_{\mathfrak P}=\sigma`$ for some prime $`\mathfrak P`$ of $`L`$ above $`\mathfrak p`$, has Dirichlet density

```math
\frac{\#C}{\#G}>0.
```

In particular this set of primes is infinite.
