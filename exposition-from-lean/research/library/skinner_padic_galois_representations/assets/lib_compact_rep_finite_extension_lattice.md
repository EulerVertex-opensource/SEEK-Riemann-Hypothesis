---
type: theorem
title: "A continuous l-adic representation of a compact group is defined over a finite extension and preserves a lattice"
status: draft
source:
  kind: paper
  paper_id: skinner_padic_galois_representations
  location: "§2 (The proof of Theorem 1), unnumbered paragraph before §2.1, p. 244 (PDF p. 4)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\ell`$ be a prime, let $`\overline{\mathbb Q}_\ell`$ be an algebraic closure of $`\mathbb Q_\ell`$ with its $`\ell`$-adic topology, let $`G`$ be a compact Hausdorff topological group, and let $`\rho\colon G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ be a continuous homomorphism. Then there is a finite extension $`K`$ of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$ such that $`\rho(G)\subseteq\mathrm{GL}_n(K)`$. Moreover, with $`\mathcal O_K`$ the ring of integers of $`K`$, the compact group $`\rho(G)`$ stabilizes an $`\mathcal O_K`$-lattice in $`K^n`$, so there is $`P\in\mathrm{GL}_n(K)`$ with

```math
P^{-1}\rho(g)P\in\mathrm{GL}_n(\mathcal O_K)\qquad\text{for all }g\in G.
```

The same then holds for every finite extension of $`K`$ inside $`\overline{\mathbb Q}_\ell`$.
