---
type: theorem
title: "Decomposition group surjects onto residue field automorphisms"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. II, Prop. (9.9) and the paragraph before it, p. 172 (PDF p. 187); Defs. (9.2)-(9.3), p. 167-168 (PDF p. 182-183); finite case: Ch. I, Prop. (9.4), p. 56-57 (PDF p. 72-73)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`L/K`$ be a normal algebraic extension, possibly infinite, let $`v`$ be a nonarchimedean valuation of $`K`$ with residue field $`\kappa`$, and let $`w`$ be a valuation of $`L`$ extending $`v`$, with valuation ring $`\mathcal O_w`$, maximal ideal $`\mathfrak m_w`$ and residue field $`\lambda=\mathcal O_w/\mathfrak m_w`$. Let $`G_w=\{\sigma\in\mathrm{Aut}(L/K):\sigma\mathcal O_w=\mathcal O_w\}`$ be the decomposition group. Then $`\lambda/\kappa`$ is normal, and the homomorphism $`G_w\to\mathrm{Aut}(\lambda/\kappa)`$ sending $`\sigma`$ to the automorphism $`x\bmod\mathfrak m_w\mapsto\sigma x\bmod\mathfrak m_w`$ is surjective.

In particular, if $`\kappa`$ is finite with $`q`$ elements, there is $`\varphi\in G_w`$ with $`\varphi(x)\equiv x^{q}\pmod{\mathfrak m_w}`$ for all $`x\in\mathcal O_w`$.
