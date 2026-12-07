---
type: definition
title: "Profinite Galois group action with open stabilizers"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsProGalois"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "39-41"
  statement_hash: "24ae002980c8"
  proof_hash: "913a30c45d00"
---

## Statement

Let $`\Gamma`$ be a group equipped with a topology, and let $`K`$ and $`\Omega`$ be fields with a specified $`K`$-algebra structure on $`\Omega`$. Suppose $`\Gamma`$ acts on $`\Omega`$ by ring automorphisms, so that each group element acts by a map preserving $`0`$, $`1`$, addition, and multiplication.

We say that $`\Gamma`$ is a profinite Galois group of $`\Omega/K`$ if the following five conditions hold.

- $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, for the given action.
- $`\Omega/K`$ is Galois.
- The given topology makes $`\Gamma`$ a topological group.
- $`\Gamma`$ is compact.
- $`\Gamma`$ is totally disconnected.

In addition, it is required that for every $`x\in\Omega`$, its stabilizer in the given action is open in the topology on $`\Gamma`$:

```math
\forall x\in\Omega,\qquad \{\gamma\in\Gamma\mid \gamma\cdot x=x\}\text{ is open in }\Gamma.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L39-L41)

```lean
/-- The profinite group Γ acts on the Galois extension Ω/K as its Galois group, with open
stabilisers. -/
class IsProGalois [TopologicalSpace Γ] extends IsGaloisGroup Γ K Ω, IsGalois K Ω,
    IsTopologicalGroup Γ, CompactSpace Γ, TotallyDisconnectedSpace Γ where
  isOpen_stabilizer (x : Ω) : @IsOpen Γ _ (stabilizer Γ x)
```
