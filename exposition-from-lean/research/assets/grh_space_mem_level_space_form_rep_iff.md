---
type: lemma
title: "The level subspace for a given subgroup and the trivial character consists of forms invariant under right translation by that subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_form_rep, grh_space_2, grh_g, grh_g_inf_2, grh_gf, grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.mem_levelSpace_formRep_iff"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "96-97"
---

## Statement

Let $`E`$ be a field equipped with a [CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index type, and let $`s\colon n\to\mathbb{Z}^{\times}`$. Let $`V`$ be an element of $`\mathrm{Space}(E,n,s)`$ [↗](../definitions/grh_space_2.md), and let $`\alpha`$ be any complex-valued function on $`G_\infty(E,s)`$ [↗](../definitions/grh_g_inf_2.md). Let $`J`$ be a subgroup of $`G_f(E,n)`$ [↗](../definitions/grh_gf.md), and let $`y`$ lie in the carrier of $`V.\mathrm{formRep}(\alpha)`$ [↗](../definitions/grh_form_rep.md). Then $`y`$ belongs to the level subspace $`\mathrm{levelSpace}(V.\mathrm{formRep}(\alpha), J)`$ for the trivial character (the subspace of the representation fixed by the action of $`J`$) if and only if $`y`$ is right $`J`$-invariant.

## Proof

By definition of the level subspace for the trivial character, $`y`$ belongs to it if and only if $`V.\mathrm{formRep}(\alpha)(k)(y)=y`$ for every $`k\in J`$. The forms are functions on $`G(E,s)`$ [↗](../definitions/grh_g.md), the product of $`G_\infty(E,s)`$ [↗](../definitions/grh_g_inf_2.md) and $`G_f(E,n)`$ [↗](../definitions/grh_gf.md). At each $`g`$ in this product, the value of $`V.\mathrm{formRep}(\alpha)(k)(y)`$ is $`y(g(1,k))`$. By subtype and function extensionality, the equality of forms for every $`k\in J`$ is equivalent to $`y(g(1,k))=y(g)`$ for every $`k\in J`$ and every such $`g`$. This is exactly the condition that $`y`$ is right $`J`$-invariant.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L96-L97)

```lean
lemma Space.mem_levelSpace_formRep_iff {J y} : y ∈ levelSpace (V.formRep α) J ↔ HasLevel y J := by
  simp [(show · = y ↔ _ from Subtype.ext_iff), funext_iff]
```
