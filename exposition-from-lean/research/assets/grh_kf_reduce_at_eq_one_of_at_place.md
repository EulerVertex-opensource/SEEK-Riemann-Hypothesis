---
type: lemma
title: "An identity local component reduces to the identity"
status: draft
source:
  kind: note
depends_on: [grh_reduce_at_eq_of_at_place]
uses_definitions: [grh_fin_place, grh_gf_at_place, grh_kf, grh_reduce_at, grh_res_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Kf.reduceAt_eq_one_of_atPlace"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "100-101"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$, and let $`k \in`$ $`K_f(E, n)`$ [↗](../definitions/grh_kf.md). Write $`\kappa_w`$ for the [residue field](../definitions/grh_res_field.md) at $`w`$. If the [local component](../definitions/grh_gf_at_place.md) $`k_w`$ equals $`1`$ in $`\mathrm{GL}_n(E_w)`$, then the [reduction modulo](../definitions/grh_reduce_at.md) $`w`$ $`k.\mathrm{reduceAt}(w)`$ equals $`1`$ in $`\mathrm{GL}_n(\kappa_w)`$.

## Proof

Applying the [formula for reduction from a local integral lift](../assets/grh_reduce_at_eq_of_at_place.md) with $`t = 1 \in \mathrm{GL}_n(\mathcal{O}_{E,w})`$ shows that the [reduction modulo the finite place](../definitions/grh_reduce_at.md) $`\mathrm{red}_w(k)`$ is the image of $`1`$ under the residue homomorphism, which is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L100-L101)

```lean
lemma Kf.reduceAt_eq_one_of_atPlace : k.1.atPlace w = 1 →
  reduceAt w k = 1 := by simpa using reduceAt_eq_of_atPlace (t := 1)
```
