---
type: lemma
title: "Continuity of a homomorphism with open kernel"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_subgroup_is_open]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Continuous.of_isOpen_ker"
  module: "Lib.General.Groups.RatModInt"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/RatModInt.lean"
  lines: "12-13"
---

## Statement

Let $`G`$ be a topological group, $`H`$ a monoid with continuous multiplication, and $`f : G \to H`$ a monoid homomorphism whose kernel $`\ker f`$ is an [open subgroup](../definitions/grh_subgroup_is_open.md) of $`G`$. Then $`f`$ is continuous.

## Proof

Because $`\ker f`$ is an open neighbourhood of $`1_G`$ on which $`f`$ is identically equal to $`1_H`$, $`f`$ tends to $`1_H`$ as its argument approaches $`1_G`$. A homomorphism from a topological group to a monoid with continuous multiplication that is continuous at $`1`$ is continuous everywhere (`continuous_of_tendsto_nhds_one`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/RatModInt.lean#L12-L13)

```lean
lemma Continuous.of_isOpen_ker (f : G →* H) (h : f.ker.IsOpen) : Continuous f :=
    continuous_of_tendsto_nhds_one f (tendsto_nhds_of_eventually_eq (h.mem_nhds f.map_one))
```
