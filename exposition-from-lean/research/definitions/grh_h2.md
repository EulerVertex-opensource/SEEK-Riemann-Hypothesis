---
type: definition
title: "Second continuous cohomology of a representation"
status: draft
depends_on: [grh_b2, grh_z2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "H2"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "41-41"
  statement_hash: "2db7a533af9a"
  proof_hash: "9e02c42d0153"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`M`$ be an $`R`$-module equipped with the discrete topology. Let $`\rho`$ be a representation of $`G`$ on $`M`$ by $`R`$-linear maps. Give $`G\times G`$ the product topology and the function space $`G\times G\to M`$ its pointwise $`R`$-module operations.

The [submodule of continuous](grh_z2.md) $`2`$-cocycles $`Z^2(\rho)`$ consists of the continuous functions $`f:G\times G\to M`$ satisfying, for every $`g,h,k\in G`$,

```math
f(gh,k)=f(g,hk)-f(g,h)+\rho(g)f(h,k).
```

The [submodule of continuous](grh_b2.md) $`2`$-coboundaries $`B^2(\rho)`$ consists of the functions $`b:G\times G\to M`$ for which there exists a continuous function $`c:G\to M`$ satisfying, for every $`g,h\in G`$,

```math
b(g,h)=\rho(g)c(h)-c(gh)+c(g).
```

With $`\iota:Z^2(\rho)\hookrightarrow (G\times G\to M)`$ the inclusion, we write $`H^2(\rho)`$ for the second continuous cohomology of $`\rho`$:

```math
H^2(\rho)=Z^2(\rho)\big/\iota^{-1}\bigl(B^2(\rho)\bigr).
```

Two continuous cocycles represent the same class exactly when their difference belongs to $`B^2(\rho)`$. The quotient has its induced additive abelian group and $`R`$-module structures. When the representation $`\rho`$ is clear from the context, we also write $`H^2(G,M)`$ for $`H^2(\rho)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L41-L41)

```lean
/-- Continuous cohomology H²(G,M): continuous 2-cocycles of ρ modulo coboundaries of continuous
1-cochains. -/
@[instance_reducible] def H2 := _ ⧸ (B2 ρ).comap (Z2 ρ).subtype deriving AddCommGroup, Module R
```
