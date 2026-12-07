---
type: definition
title: "The unipotent reduction order parameter"
status: draft
depends_on: [grh_filling_g, grh_shape_k]
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.unipOrder"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "280-280"
  statement_hash: "fa9a85e67171"
  proof_hash: "572b10c68f19"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. For filling data $`S`$ over $`E`$ of shape $`\mathfrak{s}`$, let $`g_0,g_1`$ be the two level primes of $`S`$, let $`g=g_0g_1`$ be the [level element](grh_filling_g.md), let $`f=\#\mathrm{Inf}(E)`$ be the number of infinite places of $`E`$, and put $`k=|\kappa|`$, the [number of indices](grh_shape_k.md) of $`\mathfrak s`$. The unipotent order is the natural number

```math
g^{\,f\bigl(\varrho(2k+2\varrho+1)\bigr)}.
```

We denote it simply by $`g^{f\varrho(2k+2\varrho+1)}`$. The base, exponent, and all arithmetic in the formula are in $`\mathbb N`$. This is the parameter used for the order of the reduction of the integral points of the unipotent group.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L280-L280)

```lean
/-- The number g^{fϱ(2k+2ϱ+1)}, f the number of infinite places of E; used as the order of the
reduction Ū of the integral points of the unipotent group 𝖴. -/
abbrev unipOrder := S.g ^ (numInfPlaces E * (𝔰.ϱ * (2 * 𝔰.k + 2 * 𝔰.ϱ + 1)))
```
