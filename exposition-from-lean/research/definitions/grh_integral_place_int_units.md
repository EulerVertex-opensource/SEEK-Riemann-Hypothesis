---
type: definition
title: "Unit group of the integral subring of an integral place, as a subset of A"
status: draft
depends_on: [grh_integral_place_r, grh_semilocal_field, grh_integral_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IntegralPlace.intUnits"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "280-280"
  statement_hash: "8f605b26a140"
  proof_hash: "0ac3492509fc"
uses_definitions: []
---

## Statement

Description: for an [integral place](./grh_integral_place.md) structure $`P`$ on $`A`$, we write $`R^\times`$ for the set of elements of the [integral subring](grh_integral_place_r.md) $`R`$ that are units of $`A`$ whose inverse also lies in $`R`$.

Scope and conventions: $`A`$ is a [semilocal field](grh_semilocal_field.md) that is also a ring with involution, and $`P`$ is an [integral place structure](grh_integral_place.md) on $`A`$. $`R\subseteq A`$ is the subring $`O`$ of the semilocal structure, and $`A^\times`$ is the unit group of $`A`$. A unit $`v\in A^\times`$ is identified with its underlying element of $`A`$, and its inverse $`v^{-1}`$ is taken in $`A^\times`$.

Definition (a subset of $`A`$):

```math
R^\times=\{\,u\in R \mid \exists\, v\in A^\times,\ v^{-1}\in R \ \wedge\ v=u\,\}.
```

Equivalently, $`R^\times=R\cap\{x\in A: x \text{ is a unit of } A,\ x^{-1}\in R\}`$, which is the image in $`A`$ of the unit group of the ring $`R`$. The condition $`v\in R`$ is automatic from $`u\in R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L280-L280)

```lean
def IntegralPlace.intUnits := {u ∈ P.R | ∃ v : Aˣ, v⁻¹.1 ∈ R ∧ v = u}
```
