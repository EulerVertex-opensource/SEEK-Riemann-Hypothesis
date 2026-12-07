---
type: lemma
title: "Continuity of the entrywise homomorphism between unitary groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_u_map]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.continuous_map"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "245-246"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings with involution and arbitrary topologies, $`n`$ a finite index type, $`f : R \to S`$ a continuous ring homomorphism commuting with the involutions, and $`J \in M_n(R)`$, $`J' \in M_n(S)`$ with $`J.\mathrm{map}(f) = J'`$ entrywise. Write $`U(J)`$ for the subgroup of invertible matrices $`g`$ satisfying $`g^{\mathsf H}Jg = J`$, and define $`U(J')`$ likewise. Then the induced group homomorphism [`U.map`](../definitions/grh_u_map.md) from $`U(J)`$ to $`U(J')`$ is continuous.

## Proof

Because $`U(J')`$ has the subspace topology from $`\mathrm{GL}_n(S)`$, it suffices to show that the composition $`U(J) \to \mathrm{GL}_n(R) \to \mathrm{GL}_n(S)`$ is continuous, which follows from continuity of $`f`$ applied entrywise to matrices and their inverses.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L245-L246)

```lean
lemma continuous_map [TopologicalSpace R] [TopologicalSpace S] (hf : Continuous f := by fun_prop)
    {h J' h'} : Continuous (map f h h' : U J → U J') := .subtype_mk (by simp; fun_prop) _
```
