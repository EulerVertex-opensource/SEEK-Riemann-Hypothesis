---
type: definition
title: "Being a character of a finite-dimensional complex representation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "IsChar"
  module: "Lib.General.Combinatorics.Average"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Combinatorics/Average.lean"
  lines: "86-86"
  statement_hash: "f0dd4b6db37f"
  proof_hash: "597b162ac806"
---

## Statement

For a group $`G`$ and a function $`f : G \to \mathbb{C}`$, the predicate $`\mathrm{is\,a\,character}(f)`$ says that $`f`$ is the character of some finite-dimensional complex representation of $`G`$.

**Scope and conventions.** $`G`$ is a group, and $`f : G \to \mathbb{C}`$ is a fixed function. A finite-dimensional complex representation consists of a finite-dimensional $`\mathbb{C}`$-vector space $`V`$ with a $`G`$-action $`\rho_V : G \to \mathrm{GL}(V)`$. Its character is $`\chi_V(g) = \mathrm{tr}_{\mathbb{C}}(\rho_V(g))`$.

**Definition.**

```math
\mathrm{is\,a\,character}(f) \;:\iff\; \exists\, V \text{ a finite-dimensional complex representation of } G,\ \chi_V = f,
```

where equality is equality of functions $`G \to \mathbb{C}`$, that is, $`\chi_V(g) = f(g)`$ for all $`g \in G`$.

This is a propositional definition. The zero representation is allowed, so $`f = 0`$ satisfies it. Equivalently, $`f`$ is the character of a representation of $`G`$ on $`\mathbb{C}^n`$ for some $`n\in\mathbb{N}`$, by choosing a basis of the representation space.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Combinatorics/Average.lean#L86-L86)

```lean
def IsChar := ∃ V : FDRep ℂ G, V.character = f
```
