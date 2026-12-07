---
type: definition
title: "Real-linear coordinate map for the open cell chart"
status: draft
depends_on: [grh_shape_2, grh_skew_coords, grh_frame_cols, grh_skew_column_equiv, grh_index_x0, grh_e_star, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "chartCoords"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "30-34"
  statement_hash: "604a28379b47"
  proof_hash: "0f3b2ccbcfdb"
uses_definitions: []
---

## Statement

Fix a [shape](grh_shape_2.md) $`\mathfrak s`$ consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`I=\{0,\ldots,\varrho-1\}`$, $`J=\{0,\ldots,\varrho\}`$, and $`\kappa_*=\kappa\setminus\{k_0\}`$. The ambient basis is indexed by the disjoint union $`D=I\sqcup((\kappa\sqcup\{*\})\sqcup I)`$. Write $`e(a)`$ and $`e^*(a)`$ for the indices of $`a\in I`$ in the first and last copies of $`I`$, respectively. Write $`x(j)`$ for the middle index of $`j\in\kappa`$ and $`z`$ for the middle index of $`*`$. Define $`r\colon\kappa\to D`$ by $`r(k_0)=z`$ and $`r(j)=x(j)`$ for $`j\ne k_0`$.

Write $`M_{A,B}(K)`$ for the space of matrices over $`K`$ with row indices $`A`$ and column indices $`B`$. We write $`\mathrm{coords}_{\mathfrak s}`$ for the real-linear map from $`M_{D,D}(\mathbb C)`$ to

```math
M_{J,J}(\mathbb C)\times\Bigl((\mathbb R\times\mathbb C^{\kappa_*})\times\bigl((M_{I,\kappa}(\mathbb C)\times M_{I,I}(\mathbb R))\times(M_{\kappa,\kappa}(\mathbb R)\times(M_{I,\kappa}(\mathbb C)\times M_{I,I}(\mathbb R)))\bigr)\Bigr).
```

Let $`F`$ have the standard coordinate columns indexed by $`e(a)`$ in order for $`a\in I`$, followed by the column indexed by $`z`$. Let $`F'`$ have the standard coordinate columns indexed by $`e^*(a)`$ in the same order, followed by the column indexed by $`x(k_0)`$. For $`S\in M_{D,D}(\mathbb C)`$, define its real coordinate matrix $`T`$ by

```math
T_{uv}=\frac{\mathrm{Re}S_{uv}+\mathrm{Im}S_{uv}}{\begin{cases}1&u=v,\\\sqrt{2}&u\ne v.\end{cases}}
```

Set $`A=T[r,r]`$, where for index maps $`p,q`$ the notation $`M[p,q]`$ means the matrix with entries $`M_{p(i),q(j)}`$. Define $`c\colon\kappa_*\to\mathbb C`$ by

```math
c(j)=\frac{(1+\mathrm i)A_{j,k_0}-(1-\mathrm i)A_{k_0,j}}{\sqrt{2}}.
```

This is the $`k_0`$-column of the [skew-Hermitian matrix](grh_skew_of_real.md) $`\mathrm{sk}(A)`$, with the diagonal entry omitted. The full value of the map, with the product grouping displayed, is

```math
\mathrm{coords}_{\mathfrak s}(S)=\Bigl(F'^{\mathrm H}SF,\ \bigl((A_{k_0,k_0},c),\ ((S[e,r],T[e,e]),\ (-T[x,x],(-S[e^*,x],-T[e^*,e^*])))\bigr)\Bigr).
```

Here $`\mathrm H`$ denotes conjugate transpose. The definition takes every complex matrix $`S`$ on $`D`$ and includes the case $`\varrho=0`$, in which each block indexed by $`I`$ has the corresponding empty rows or columns.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/CellNeighbourhood.lean#L30-L34)

```lean
/-- The real-linear map from square matrices S to the parameter space of the chart
`openCellChart` that reads each parameter from a block of S; its Z-component is F'ᴴSF,
with F = `Shape.frameCols` and F' = `Shape.dualFrameCols`. -/
noncomputable def chartCoords {𝔰 : Shape} := let r i := inr (inl (ite (i = 𝔰.k₀) (inr ()) (inl i)))
  let R S w d := ((skewCoords S).submatrix w w, S.submatrix d w, (skewCoords S).submatrix d d)
  (⟨⟨fun S ↦ (𝔰.dualFrameColsᴴ * S * 𝔰.frameCols, ((skewColumnEquiv 𝔰.k₀).symm (R S r inl).1).1,
    (R S r inl).2, -R S 𝔰.indexX₀ eStar), by simp [R, submatrix_add, ↓neg_add,
         -skewColumnEquiv_spec]⟩, by simp [R, submatrix_smul, -skewColumnEquiv_spec]⟩ : _ →ₗ[ℝ] _)
```
