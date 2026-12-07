---
type: lemma
title: "The absolute field norm on $K$ equals the squared complex modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_quad_field_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "QuadField.abs_norm_eq_norm_sq"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "110-111"
---

## Statement

Let $`d \in \mathbb{N}`$ satisfy $`d \equiv 3 \pmod{4}`$ and let $`K = \mathbb{Q}(\sqrt{-d})`$ be the [imaginary quadratic field](../definitions/grh_quad_field_2.md) embedded in $`\mathbb{C}`$. Then for every $`x \in K`$,

```math
\left|\mathrm{N}_{K/\mathbb{Q}}(x)\right| = |x|^2.
```

## Proof

The product formula relating the absolute field norm to the infinite places of $`K`$ (`NumberField.InfinitePlace.prod_eq_abs_norm`) expresses $`|\mathrm{N}_{K/\mathbb{Q}}(x)|`$ as the product over the infinite places of $`K`$ of $`|x|_v^{n_v}`$, where $`n_v`$ is the archimedean local degree (one at a real place and two at a complex place). Since $`K`$ is imaginary quadratic, it has a unique infinite place, which is complex ($`n_v = 2`$) and corresponds to the embedding $`K \hookrightarrow \mathbb{C}`$, so the product reduces to $`|x|^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L110-L111)

```lean
lemma abs_norm_eq_norm_sq (x : QuadField d) : |(norm ℚ x : ℝ)| = ‖x.1‖ ^ 2 := by simpa using!
  (prod_eq_abs_norm x).symm
```
