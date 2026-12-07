---
type: definition
title: "The additive subgroup of trivialised cocycles"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.trivialisedCocycles"
  module: "Lib.ClassField.GaloisCohomology.DiscreteUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/DiscreteUnits.lean"
  lines: "159-160"
  statement_hash: "5bb9c8181e5b"
  proof_hash: "40338c0bbb8f"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, let $`X`$ be a set with a left action of $`G`$, and let $`I\subseteq G`$ be any subset. Let $`V`$ be an $`R`$-module with the discrete topology, equipped with an $`R`$-linear representation $`\rho`$ of $`G`$ for which $`(g,v)\mapsto\rho(g)v`$ is continuous on $`G\times V`$ with the product topology.

We write $`\widetilde Z^1_I(X,V)`$ for the additive subgroup of trivialised cocycles: the subgroup of $`(X\to V)\times(G\to V)`$ consisting of pairs $`(f,z)`$ such that $`z`$ is continuous, the identity

```math
\rho(g)f(x)=f(g\cdot x)+z(g)
```

holds for every $`g\in G`$ and every $`x\in X`$, and $`z(g)=0`$ for every $`g\in I`$. Addition and negation are pointwise in both coordinates, and the zero element is the pair of zero functions. The function $`f`$ is an arbitrary function subject to the displayed identity, with no continuity requirement.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/DiscreteUnits.lean#L159-L160)

```lean
/-- Trivialised cocycles: pairs of f : X → V and continuous z : G → V vanishing on I, with g
f(g⁻¹x) = f(x) + z(g) for all g, x. -/
def trivialisedCocycles := ofSub {p : (X → V) × _ | Continuous p.2 ∧ (∀ g x, V.ρ g (p.1 x) = p.1
  (g • x) + p.2 g) ∧ ∀ g ∈ I, p.2 g = 0} ⟨0, by continuity⟩ (by simp_all [Continuous.add]; grind)
```
