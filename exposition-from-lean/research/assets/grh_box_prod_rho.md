---
type: lemma
title: "Compatibility of the box product with Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_rho_box_prod]
uses_definitions: [grh_box_prod, grh_space_u3f1, grh_space_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.boxProd_rho"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "90-91"
  statement_hash: "d531b06510f6"
  proof_hash: "ad4fa83aa3a6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n_2,n_1`$ be finite index sets with sign functions $`s:n\to\mathbb Z^\times`$, $`s_2:n_2\to\mathbb Z^\times`$, and $`s_1:n_1\to\mathbb Z^\times`$. Let $`e:n_1\sqcup n_2\to n`$ be a bijection satisfying $`s\circ e=s_1\sqcup s_2`$, where $`\sqcup`$ on functions denotes the function defined by the two given functions on the corresponding summands. Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$, $`V_1`$ for $`(E,n_1,s_1)`$, and $`V_2`$ for $`(E,n_2,s_2)`$, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$.

Write $`\varrho_U(y)`$ for the [Heisenberg operators](../definitions/grh_space_u3f1.md) on the Banach model $`\mathcal S(U)`$ and $`\boxtimes`$ for the [box product](../definitions/grh_box_prod.md) from $`\mathcal S(V_1)\times\mathcal S(V_2)`$ to $`\mathcal S(V)`$ determined by $`e`$. For every $`y_1:n_1\to\mathbb A_E`$, $`y_2:n_2\to\mathbb A_E`$, $`f_1\in\mathcal S(V_1)`$, and $`f_2\in\mathcal S(V_2)`$, where $`\mathbb A_E`$ is the adele ring of $`E`$, one has
```math
\bigl(\varrho_{V_1}(y_1)f_1\bigr)\boxtimes\bigl(\varrho_{V_2}(y_2)f_2\bigr)
=\varrho_V\bigl((y_1\sqcup y_2)\circ e^{-1}\bigr)\bigl(f_1\boxtimes f_2\bigr).
```

## Proof

Put $`x=(y_1\sqcup y_2)\circ e^{-1}`$ and let $`\iota_i\colon n_i\to n_1\sqcup n_2`$ be the inclusions of the two summands. Then $`x\circ e\circ\iota_i=y_i`$ for $`i=1,2`$, so the claim is the [equivariance of the box product under adelic Heisenberg operators](./grh_rho_box_prod.md) applied to $`x`$, read from right to left.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L90-L91)

```lean
/-- When the coordinates and signs of V split into those of V₁ and V₂, ϱ(y₁)f₁ ⊠ ϱ(y₂)f₂ =
ϱ(y)(f₁ ⊠ f₂), where y is the vector with parts y₁ and y₂. -/
lemma Space.boxProd_rho y₁ y₂ f₁ f₂ : boxProd hs (V₁.ϱ y₁ f₁) (V₂.ϱ y₂ f₂) =
  V.ϱ ((y₁ ⊕ᵥ y₂) ∘ e.symm) (boxProd hs f₁ f₂) := by simp [rho_boxProd, comp_def]
```
