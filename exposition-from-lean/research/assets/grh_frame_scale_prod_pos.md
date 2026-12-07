---
type: lemma
title: "Positivity of the frame scale product"
status: draft
source:
  kind: note
depends_on: [grh_frame_scale_sq_pos]
uses_definitions: [grh_frame_scale_prod, grh_filling_2, grh_frame_scale_sq]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameScaleProd_pos"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "179-179"
  statement_hash: "e3db5152a884"
  proof_hash: "96d06d293dfe"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak{s})`$, and set $`k=|\kappa|`$. For each infinite place $`v`$ of $`E`$ and each $`a\in\{0,\ldots,\varrho\}`$, write $`\lambda_v(e_a)^2`$ for the real [squared frame scale](../definitions/grh_frame_scale_sq.md). Then the real [frame scale product](../definitions/grh_frame_scale_prod.md) $`\Lambda^{\mathrm{fr}}_S`$ is strictly positive.

```math
0<\prod_{v\in V_E^\infty}\prod_{a=0}^{\varrho}\bigl(\lambda_v(e_a)^2\bigr)^{k+2(\varrho-a)}.
```

## Proof

Fix an infinite place $`v`$ and an index $`a\in\{0,\ldots,\varrho\}`$. By [positivity of the squared frame scale](grh_frame_scale_sq_pos.md), $`\lambda_v(e_a)^2>0`$. Since $`a\le\varrho`$, the natural-number subtraction $`\varrho-a`$ agrees with ordinary subtraction, and $`k+2(\varrho-a)`$ is a natural number. Hence the corresponding factor is strictly positive, including when the exponent is zero and the factor equals $`1`$. A finite product of positive numbers is positive, so the inner product is positive for each $`v`$. The infinite places of a number field form a finite set, so the same rule gives positivity of the outer product. The finite-product rule includes the empty product, which equals $`1`$. The resulting product is $`\Lambda^{\mathrm{fr}}_S`$ by definition.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L179-L179)

```lean
lemma frameScaleProd_pos : 0 < S.frameScaleProd := prod_pos (by simp [prod_pos])
```
