---
type: lemma
title: "Nonzero relative index of a level subgroup"
status: draft
source:
  kind: note
depends_on: [grh_is_compact_kf]
uses_definitions: [grh_gf, grh_is_level_2, grh_kf]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "relIndex_ne_zero_of_isLevel"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "144-145"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`K \le`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md) be a [level subgroup](../definitions/grh_is_level_2.md). Then the relative index $`[K_f(E, n) : K]`$ of $`K`$ in $`K_f(E, n)`$ [↗](../definitions/grh_kf.md) is nonzero (meaning finite).

## Proof

Because $`K_f(E, n)`$ [is compact](../assets/grh_is_compact_kf.md) and the level subgroup $`K`$ is open in $`G_f(E, n)`$, the open cover of $`K_f(E, n)`$ by cosets of $`K`$ has a finite subcover, so the relative index is finite and hence nonzero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L144-L145)

```lean
@[simp] lemma relIndex_ne_zero_of_isLevel K [h : IsLevel K] : K.relIndex (Kf E n) ≠ 0 :=
  isCompact_Kf.relIndex_ne_zero h.2
```
