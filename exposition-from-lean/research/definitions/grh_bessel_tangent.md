---
type: definition
title: "The continuous real-linear Bessel tangent map"
status: draft
depends_on: [grh_shape_2, grh_definite_cols, grh_dual_cols, grh_skew_of_real, grh_unipotent_params]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselTangent"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "38-41"
  statement_hash: "2582b0612f8a"
  proof_hash: "bfa1ce972297"
---

## Statement

Let $`\mathfrak s`$ be a [shape](grh_shape_2.md) with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`A=\{0,\ldots,\varrho-1\}`$ and $`I=A\sqcup((\kappa\sqcup\{z\})\sqcup A)`$, where $`\{z\}`$ labels the singleton in the middle block. Let $`W=[x_k]_{k\in\kappa}\in\mathbb C^{I\times\kappa}`$ be the [matrix of definite columns](grh_definite_cols.md), whose $`j`$-th column is the standard coordinate vector for $`j`$ in the middle block. Let $`D=[e_1^*,\ldots,e_\varrho^*]\in\mathbb C^{I\times A}`$ be the [matrix of last-block columns](grh_dual_cols.md), whose $`a`$-th column is the standard coordinate vector for $`a`$ in the last block.

We write $`\mathfrak b_{\mathfrak s}`$ for the Bessel tangent map, the continuous $`\mathbb R`$-linear map

```math
\mathbb C^{\kappa\times\kappa}\times\bigl(\mathbb C^{A\times\kappa}\times\mathbb R^{A\times A}\bigr)\longrightarrow\mathbb C^{I\times I}
```

whose value at $`(\eta,(b,c))`$ is

```math
(W\eta+Db)W^{\mathrm H}+\bigl(D\mathrm{sk}(c)-Wb^{\mathrm H}\bigr)D^{\mathrm H}.
```

Here $`M^{\mathrm H}`$ denotes the conjugate transpose, and the second factor of the domain is the space of [unipotent parameters](grh_unipotent_params.md). The [skew-Hermitian matrix](grh_skew_of_real.md) $`\mathrm{sk}(c)\in\mathbb C^{A\times A}`$ is given by

```math
\mathrm{sk}(c)_{aa'}=\begin{cases}
\mathrm i\,c_{aa}, & a=a',\\
\dfrac{(1+\mathrm i)c_{aa'}-(1-\mathrm i)c_{a'a}}{\sqrt{2}}, & a\ne a',
\end{cases}
```

with the real entries of $`c`$ viewed as complex numbers. The map $`\mathfrak b_{\mathfrak s}`$ is additive, compatible with real scalar multiplication, and continuous in the usual finite-dimensional matrix topologies.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/CellNeighbourhood.lean#L38-L41)

```lean
/-- The real-linear map (η, b, c) ↦ (Wη + Db)Wᴴ + (D·sk(c) − Wbᴴ)Dᴴ, where W, D have columns
x_i, e*_a and sk is `skewOfReal`. -/
noncomputable def besselTangent {𝔰 : Shape} :=
    (.mk ⟨⟨fun (η, b, c) ↦ (𝔰.definiteCols * η + 𝔰.dualCols * b) * 𝔰.definiteColsᴴ +
  (𝔰.dualCols * skewOfReal c - 𝔰.definiteCols * bᴴ) * 𝔰.dualColsᴴ, by
    simp; grind⟩, by simp [star_trivial, smul_sub]⟩ : Matrix 𝔰.κ _ ℂ × 𝔰.UnipotentParams →L[ℝ] _)
```
