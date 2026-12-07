---
type: definition
title: "Degree-zero coboundary map"
status: draft
depends_on: [lib_continuous_cochain_cohomology]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "d0"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "25-25"
  statement_hash: "3f656ff2e078"
  proof_hash: "b2c60db3b54a"
---

## Statement

Let $`R`$ be a commutative ring, $`G`$ a group, $`M`$ an $`R`$-module, and $`\rho\colon G\to\mathrm{End}_R(M)`$ an $`R`$-linear representation, viewed as a monoid homomorphism into the endomorphisms under composition. Equip the set $`M^G`$ of all functions $`G\to M`$ with pointwise addition and scalar multiplication. We write $`d_0\colon M\to M^G`$ for the degree-zero coboundary map, the $`R`$-linear map with underlying function defined, for every $`m\in M`$ and $`g\in G`$, by

```math
(d_0(m))(g)=\rho(g)(m)-m.
```

Its coordinate at $`g`$ is the difference of linear maps $`\rho(g)-\mathrm{id}_M`$. Its linearity means $`d_0(m+m')=d_0(m)+d_0(m')`$ for all $`m,m'\in M`$ and $`d_0(am)=a\,d_0(m)`$ for all $`a\in R`$ and $`m\in M`$. Both identities hold pointwise by the linearity of the coordinate maps.


## Relation to the standard definition

When $`G`$ is a topological group acting continuously on $`M`$ with the discrete topology, $`d_0`$ is the coboundary $`\partial^0\colon C^0(G,M)=M\to C^1(G,M)`$ of [Continuous cochain cohomology of a profinite group](../library/neukirch_cohomology_number_fields/definitions/lib_continuous_cochain_cohomology.md), $`(\partial^0m)(g)=\rho(g)m-m`$, followed by the inclusion of continuous cochains into all functions $`G\to M`$. The definition here needs no topology on $`G`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L25-L25)

```lean
/-- The R-linear map from M to functions G → M sending m to g ↦ ρ(g)m − m. -/
abbrev d0 := LinearMap.pi (ρ · - .id)
```
