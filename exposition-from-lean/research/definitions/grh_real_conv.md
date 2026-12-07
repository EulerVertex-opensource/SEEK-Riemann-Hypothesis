---
type: definition
title: "Right convolution over the archimedean unitary group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g, grh_g_inf_2, grh_cm_type_2, grh_haar_u]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "realConv"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "139-139"
---

## Statement

Let $`E`$ be a field equipped with a [CM type structure](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, and let $`s \colon n \to \mathbb{Z}^\times`$ be a sign vector.

Let $`k \colon G_\infty(E, s) \to \mathbb{C}`$ be a function on the [archimedean unitary group](../definitions/grh_g_inf_2.md) and let $`F \colon G(E, s) \to \mathbb{C}`$ be a function on the [adelic unitary group](../definitions/grh_g.md). The right convolution $`\mathrm{realConv}(k, F) \colon G(E, s) \to \mathbb{C}`$ is defined by

```math
\mathrm{realConv}(k, F)(g) = \int_{G_\infty(E, s)} k(x)\, F(g \cdot (x, 1))\, dx.
```

Here $`dx`$ is the product over the infinite places of $`E`$ of the [compact-dual Haar measures](../definitions/grh_haar_u.md) $`\mathrm{haarU}(\mathrm{diag}(s))`$. For each $`g \in G(E, s)`$, the Bochner integral is defined to be zero if its integrand fails to be integrable with respect to $`dx`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L139-L139)

```lean
def _root_.realConv (k F : _ → ℂ) (g : G E s) := ∫ x, k x * F (g * (x, 1))
```
