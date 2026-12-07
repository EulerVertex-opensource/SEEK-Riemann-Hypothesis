---
type: definition
title: "Right regular representation of a group on functions valued in a module"
status: draft
source:
  kind: note
  location: "Appendix A, item A.67 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "rightRegular"
  module: "Lib.General.LinearAlgebra.PartialDerivComm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartialDerivComm.lean"
  lines: "87-88"
---

## Statement

The right regular representation sends each group element $`g`$ to the linear map on $`W`$-valued functions on $`G`$ given by right translation by $`g`$.

**Scope and conventions.** Let $`G`$ be a group, $`A`$ a commutative semiring, and $`W`$ an additive commutative monoid with an $`A`$-module structure. The function space $`G \to W`$ carries the pointwise $`A`$-module structure. A representation of $`G`$ over $`A`$ on $`V`$ is a monoid homomorphism $`G \to^* (V \to_A V)`$, that is, a homomorphism from $`G`$ to the monoid of $`A`$-linear endomorphisms of $`V`$.

**Definition.** $`\rho`$ is the right regular representation of $`G`$ over $`A`$ on $`V = (G \to W)`$ defined by

```math
\rho(g)(F) = F \circ (\,\cdot\, * g\,), \qquad \text{that is,} \qquad (\rho(g)F)(x) = F(x g)
```

for all $`g \in G`$, $`F : G \to W`$ and $`x \in G`$. Here $`\rho(g)`$ is $`A`$-linear because it acts by precomposition with the map $`x \mapsto x g`$.

**Well-definedness.** The two obligations are $`\rho(1) = \mathrm{id}`$ and $`\rho(gh) = \rho(g)\circ\rho(h)`$. The first follows from $`x\cdot 1 = x`$. The second follows from associativity: $`(\rho(g)\rho(h)F)(x) = (\rho(h)F)(xg) = F(xgh)`$, which equals $`(\rho(gh)F)(x)`$. These identities verify the representation laws, and the displayed formula gives the value of $`\rho(g)F\,x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartialDerivComm.lean#L87-L88)

```lean
@[simps! apply_apply] def rightRegular : Representation A G (G → W) := by
  use! fun g ↦ .funLeft A W (· * g) <;> aesop (add simp mul_assoc)
```
