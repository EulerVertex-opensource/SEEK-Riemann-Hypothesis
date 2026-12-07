---
type: definition
title: "Involution of Bessel basis indices swapping e_a and e*_a"
status: draft
depends_on: [grh_bessel_index, grh_shape_2, grh_split_index, grh_middle_index, grh_e_star]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "oppositeIndex"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "21-21"
  statement_hash: "7f388180cb87"
  proof_hash: "7f388180cb87"
uses_definitions: []
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), that is, a natural number $`\varrho`$, a finite set $`\kappa`$ and a base point $`k_0\in\kappa`$. Its [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ is the [split index set](grh_split_index.md) of $`\varrho`$ over the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, namely

```math
I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup\bigl((\kappa\sqcup\{z\})\sqcup\{0,\dots,\varrho-1\}\bigr).
```

It has three blocks: the first copy of $`\{0,\dots,\varrho-1\}`$ indexes the $`e_a`$, the middle block $`\kappa\sqcup\{z\}`$ indexes the basis of $`V_\varrho=X_0\oplus\langle z\rangle`$, and the last copy indexes the $`e_a^*`$. Write $`e_a`$ for the element $`a`$ of the first block, and $`e_a^*`$ for the [index](grh_e_star.md) of $`e_a^*`$, the element $`a`$ of the last block. We write $`i\mapsto i^{\mathrm{op}}`$ for the map $`I_{\mathrm{Bessel}}\to I_{\mathrm{Bessel}}`$ defined by cases:

```math
e_a^{\mathrm{op}}=e_a^*,\qquad (e_a^*)^{\mathrm{op}}=e_a,\qquad i^{\mathrm{op}}=i\quad\text{for every index } i \text{ in the middle block}.
```

The only inputs are the shape $`\mathfrak s`$ and the index.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L21-L21)

```lean
/-- The involution of the basis indices that exchanges e_a and e*_a and fixes the indices of the
middle block. -/
def oppositeIndex : 𝔰.BesselIndex → 𝔰.BesselIndex | inl a => eStar a | eStar a => inl a | i => i
```
