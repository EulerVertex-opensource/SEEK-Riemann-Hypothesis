---
type: definition
title: "The submodule of continuous $1$-cocycles"
status: draft
depends_on: [lib_continuous_cochain_cohomology]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Z1"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "21-22"
  statement_hash: "858d6e53350e"
  proof_hash: "efafdd6ca3f8"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`M`$ be an $`R`$-module equipped with the discrete topology. Let $`\rho`$ be an $`R`$-linear representation of $`G`$ on $`M`$, with $`\rho(g)(m)`$ denoting the action of $`g`$ on $`m`$. We write $`Z^1(\rho)`$ for the $`R`$-submodule of continuous $`1`$-cocycles, the submodule of the space of all functions $`G\to M`$ with underlying set

```math
\bigl\{f:G\to M\mid f\text{ is continuous and }\forall g,h\in G,\ f(gh)=f(g)+\rho(g)(f(h))\bigr\}.
```

The zero function belongs to this set, and the set is closed under pointwise addition and pointwise multiplication by every scalar in $`R`$.


## Relation to the standard definition

When the action map $`G\times M\to M`$ is continuous, so that $`M`$ is a discrete $`G`$-module, $`Z^1(\rho)`$ is the group $`Z^1(G,M)`$ of continuous $`1`$-cocycles of [Continuous cochain cohomology of a profinite group](../library/neukirch_cohomology_number_fields/definitions/lib_continuous_cochain_cohomology.md). The definition here uses the same cocycle identity without assuming that the action is continuous.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L21-L22)

```lean
/-- The continuous 1-cocycles of ρ: the R-module of continuous f: G → M with f(gh) = f(g) +
ρ(g)f(h). -/
def Z1 := mk (R := R) ⟨⟨{f | Continuous f ∧ ∀ g h, f (g * h) = f g + ρ g (f h)},
  by simp_all [Continuous.add, add_add_add_comm]⟩, by continuity⟩ (by continuity)
```
