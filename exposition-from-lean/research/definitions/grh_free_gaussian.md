---
type: definition
title: "Free Gaussian on the complex unitary group"
status: draft
depends_on: [grh_e_star, grh_shape_2, grh_bessel_index, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "freeGaussian"
  module: "Lib.DiscreteSeries.Bruhat.ComplexFloorMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean"
  lines: "17-19"
  statement_hash: "04a9e3aa7025"
  proof_hash: "c26362ab67b8"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$ counts the hyperbolic planes, $`\kappa`$ is a finite index set for the basis of $`X_0`$, and $`k_0\in\kappa`$ is a distinguished index. Write $`I=I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ for the [Bessel index set](grh_bessel_index.md), with $`e_b`$ and $`e_b^*`$ denoting the indices in the first and last blocks for $`b\in\{0,\ldots,\varrho-1\}`$ (the [index](grh_e_star.md) $`e_b^*`$ is the element $`b`$ of the last block). The [floor](grh_floor_of.md) $`\mathrm{fl}\colon I\to\mathbb N`$ assigns floor $`b`$ to $`e_b`$ and $`e_b^*`$, floor $`\varrho`$ to $`z`$, and floor $`\varrho+1`$ to every index in $`\kappa`$.

Let $`G_1`$ be the complex unitary group of the form with these $`\varrho`$ hyperbolic planes, Gram matrix equal to the identity on $`X_0`$, and Gram entry $`-1`$ at $`z`$. For any $`l\in\mathbb N`$ and $`g\in G_1`$, write $`g_{i,j}`$ for the entries of the underlying matrix in this basis. We write $`\mathcal G_l(g)\in[0,\infty]`$ for the free Gaussian

```math
\mathcal G_l(g)
=
\exp\!\left(-\pi\sum_{\substack{0\le b<\varrho\\ b< l}}
\left[\sum_{\substack{i\in I\\ b<\mathrm{fl}(i)}}|g_{i,e_b^*}|^2
+\bigl(\mathrm{Im}g_{e_b,e_b^*}\bigr)^2\right]\right).
```

Here $`|\cdot|`$ is the complex modulus. The right-hand side is a positive real number, viewed in the extended nonnegative reals. Empty sums are zero, so an empty outer sum gives $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean#L17-L19)

```lean
/-- The Gaussian exp(−π Σ_{b<l}(Σ_i |g_{i,e*_b}|² + (Im g_{e_b,e*_b})²)) on G₁, the inner sum
over the basis indices i of floor (`floorOf`) greater than b. -/
noncomputable abbrev freeGaussian l (g : 𝔰.G₁) := ‖rexp (-π * ∑ b with b.1 < l,
  let w :=
    g.1.1 *ᵥ Pi.single (eStar b) 1; ∑ i with b < floorOf i, ‖w i‖ ^ 2 + (w (.inl b)).im ^ 2)‖ₑ
```
