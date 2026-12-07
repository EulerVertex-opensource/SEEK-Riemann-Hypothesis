---
type: lemma
title: "Integral units are exactly the units of the distinguished subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_semilocal_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isIntegralUnit_iff_isUnit"
  module: "Lib.General.Topology.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Topology/LocalDefs.lean"
  lines: "77-78"
---

## Statement

Let $`F`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with distinguished compact open subring $`O \subseteq F`$, and let $`u \in O`$. Then $`u`$ is an integral unit ($`\mathrm{IsIntegralUnit}(u)`$, meaning $`u \in O`$ and there exists $`s \in O`$ with $`s u = 1`$) if and only if $`u`$ is a unit in the commutative ring $`O`$.

## Proof

Since $`u \in O`$ already holds and $`O`$ is commutative, the existence of $`s \in O`$ with $`s u = 1`$ in $`F`$ is equivalent to the existence of a left inverse of $`u`$ in the subring $`O`$, which is equivalent to $`u`$ being a unit of $`O`$ (`isUnit_iff_exists_inv'`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Topology/LocalDefs.lean#L77-L78)

```lean
lemma isIntegralUnit_iff_isUnit {u : V.O} : IsIntegralUnit u.1 ↔
  IsUnit u := by simp [isUnit_iff_exists_inv', Subtype.ext_iff]
```
