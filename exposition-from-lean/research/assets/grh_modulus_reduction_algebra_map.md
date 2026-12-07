---
type: lemma
title: "Adelic reduction of an algebraic integer"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_2, grh_modulus_reduction, grh_modulus_res_ring]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Modulus.reduction_algebraMap"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "88-88"
---

## Statement

Let $`E`$ be a CM number field and let $`\mathfrak{m}`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$. Then for every algebraic integer $`a \in \mathcal{O}_E`$, the [adelic reduction map](../definitions/grh_modulus_reduction.md) $`\mathfrak{m}.\mathrm{reduction} : \widehat{\mathcal{O}}_E \to \mathfrak{m}.\mathrm{ResRing}`$ sends the diagonal image of $`a`$ in $`\widehat{\mathcal{O}}_E`$ to the residue class of $`a`$ in the [residue ring](../definitions/grh_modulus_res_ring.md) $`\mathcal{O}_E / \mathfrak{m}`$.

## Proof

This holds directly by the defining specification of $`\mathfrak{m}.\mathrm{reduction}`$, which requires $`\mathfrak{m}.\mathrm{reduction}`$ to extend the canonical quotient map $`\mathcal{O}_E \to \mathcal{O}_E / \mathfrak{m}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L88-L88)

```lean
@[simp] lemma reduction_algebraMap a : 𝔪.reduction (algebraMap (𝓞 E) _ a) = a := by grind
```
