---
type: definition
title: "Reduction of integral invertible matrices at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_int_gl_2, grh_loc_int_2, grh_res_field, grh_int_gl_map]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "reduceGL"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "39-39"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set, and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. The reduction homomorphism $`\mathrm{red}_w`$ is the group homomorphism from $`\mathrm{intGL}_n(\mathcal{O}_{E,w})`$ [↗](../definitions/grh_int_gl_2.md) to $`\mathrm{GL}_n(k_w)`$ [induced entrywise](../definitions/grh_int_gl_map.md) by the residue map from the [local ring of integers](../definitions/grh_loc_int_2.md) $`\mathcal{O}_{E,w}`$ to the [residue field](../definitions/grh_res_field.md) $`k_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L39-L39)

```lean
def reduceGL := intGL.map (n := n) (O := v.integer) (S := ResField w) (residue (LocInt w))
```
