---
type: definition
title: "Cardinality bound for trivialised cocycles"
status: draft
depends_on: [grh_trivialised_cocycles]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.HasFewCocycles"
  module: "Lib.ClassField.GaloisCohomology.DiscreteUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/DiscreteUnits.lean"
  lines: "164-164"
  statement_hash: "332e6f4e6938"
  proof_hash: "a4180038cb48"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`X`$ be a set with a left $`G`$-action. Let $`I\subseteq G`$ be any subset and let $`k\in\mathbb N`$. Let $`V`$ be a discrete $`R`$-module with a $`G`$-representation. Its data consist of a carrier $`V`$, an abelian group structure on $`V`$, an $`R`$-module structure on that group, a topology on $`V`$ with the requirement that it is discrete, and an $`R`$-linear representation $`\rho`$ of $`G`$ on $`V`$. The action map $`(g,v)\mapsto\rho(g)v`$ is jointly continuous.

Write $`\widetilde Z^1_I(X,V)`$ for the [additive subgroup of trivialised cocycles](grh_trivialised_cocycles.md) in $`V^X\times V^G`$, with pointwise addition, consisting of the pairs $`(f,z)`$ with $`f\colon X\to V`$ and $`z\colon G\to V`$ such that $`z`$ is continuous and

```math
\rho(g)f(x)=f(g\cdot x)+z(g)\qquad\text{for every }g\in G\text{ and every }x\in X,
```

and $`z(g)=0`$ for every $`g\in I`$.

For any set $`S`$, let $`\#S`$ be its cardinality if it is finite and $`0`$ otherwise. We say that $`V`$ has few trivialised cocycles (for $`X`$, $`I`$ and $`k`$) if

```math
0<\#\widetilde Z^1_I(X,V)\leq(\#V)^k.
```

Here the power is taken in $`\mathbb N`$, with $`0^0=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/DiscreteUnits.lean#L164-L164)

```lean
/-- The group `DiscreteModule.trivialisedCocycles` of cocycles in V vanishing on I with
trivialisations at the points of X is finite, of order at most (#V)^k. -/
abbrev HasFewCocycles := .card (trivialisedCocycles X I V) ∈ Set.Ioc 0 (.card V ^ k)
```
