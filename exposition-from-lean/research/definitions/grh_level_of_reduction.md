---
type: definition
title: "Reduction homomorphism on the congruence subgroup $K^{\\mathrm{cong}}(w,H)$, where $w$ is a family of finite places and $H$ is a subgroup of the product of their residue-field general linear groups"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_kf, grh_level_of_2, grh_res_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "levelOf.reduction"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "127-128"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`w \colon \iota \to \mathrm{FinPlace}(E)`$ be a family of [finite places](../definitions/grh_fin_place.md), and let $`H \le \prod_{i \in \iota} \mathrm{GL}_n(k_{w_i})`$ be a subgroup of the product of general linear groups over the [residue fields](../definitions/grh_res_field.md). The product reduction map $`\mathrm{red}_w`$ from $`K_f(E, n)`$ [↗](../definitions/grh_kf.md) to $`\prod_{i \in \iota} \mathrm{GL}_n(k_{w_i})`$ has reduction at $`w_i`$ as its $`i`$-th coordinate. The reduction homomorphism is the group homomorphism from $`\mathrm{levelOf}(w, H)`$ [↗](../definitions/grh_level_of_2.md) to $`H`$ obtained by restricting this product reduction map to $`\mathrm{levelOf}(w, H)`$ (via $`\mathrm{levelOf}(w, H) \le K_f(E, n)`$ [↗](../assets/grh_level_of_le_kf.md)) and codomain-restricting to $`H`$ (using the [characterization](../assets/grh_mem_level_of.md) of $`\mathrm{levelOf}(w, H)`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L127-L128)

```lean
def levelOf.reduction : levelOf w H →* H :=
  ((reduceFamily w).comp (inclusion levelOf_le_Kf)).codRestrict _ (mem_levelOf.1 ·.2 |>.2)
```
