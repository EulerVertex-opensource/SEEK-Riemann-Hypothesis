---
type: theorem
title: "Fundamental theorem of infinite Galois theory"
status: draft
source:
  kind: textbook
  paper_id: neukirch_algebraic_number_theory
  location: "Ch. IV, Prop. (1.1) and Theorem (1.2) with proof, p. 262-264 (PDF p. 276-278); total disconnectedness: remark after Def. (1.3), p. 264 (PDF p. 278), and §1, Exercise 3, p. 265 (PDF p. 279)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Omega/K`$ be a Galois extension, possibly infinite, and let $`G=\mathrm{Gal}(\Omega/K)`$ carry the Krull topology, in which the cosets $`\sigma\mathrm{Gal}(\Omega/M)`$, for $`\sigma\in G`$ and $`M/K`$ a finite subextension of $`\Omega`$, form a basis of open sets. Then $`G`$ is a compact, Hausdorff, totally disconnected topological group. For every intermediate field $`K\subseteq L\subseteq\Omega`$ the group $`\mathrm{Gal}(\Omega/L)`$ is a closed subgroup of $`G`$, and the assignment

```math
L\longmapsto\mathrm{Gal}(\Omega/L)
```

is an inclusion-reversing bijection from the set of intermediate fields onto the set of closed subgroups of $`G`$, with inverse $`H\mapsto\Omega^H=\{x\in\Omega:\sigma x=x\text{ for all }\sigma\in H\}`$; in particular $`\mathrm{Gal}(\Omega/\Omega^H)=H`$ for every closed subgroup $`H`$. Under this bijection the open subgroups correspond to the finite extensions $`L/K`$, and then $`[G:\mathrm{Gal}(\Omega/L)]=[L:K]`$.
