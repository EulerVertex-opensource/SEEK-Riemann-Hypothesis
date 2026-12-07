---
type: lemma
title: "The principal minor on all indices equals the determinant"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "principalMinor_of_forall"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "145-145"
  statement_hash: "835755a0f9be"
  proof_hash: "8e4c362503eb"
---

## Statement

Let $`n`$ be a finite index set, let $`x=(x_{ij})_{i,j\in n}`$ be a complex matrix, and let $`p`$ be a decidable predicate on $`n`$, with $`J`$ the set of indices satisfying $`p`$. If $`p(i)`$ holds for every $`i\in n`$, then
```math
\det x_{J,J}=\det x.
```
Here $`\det x_{J,J}`$ is the [principal minor](../definitions/grh_principal_minor.md) obtained by taking the determinant of the square submatrix indexed in both coordinates by $`J`$. The statement also includes the empty index set.

## Proof

Since $`p(i)`$ holds for every $`i\in n`$, the inclusion $`J\hookrightarrow n`$ is a bijection. Under this bijection in both coordinates, the entry of $`x_{J,J}`$ at $`(i,j)`$ is $`x_{ij}`$. Simultaneously relabeling the rows and columns preserves the determinant, so $`\det x_{J,J}=\det x`$. If $`n`$ is empty, both determinants equal $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L145-L145)

```lean
lemma principalMinor_of_forall (h : ∀ i, p i) : principalMinor x p = x.det := by aesop
```
