---
type: lemma
title: "Transformation of the frame Gram matrix under left and right Bessel unipotent multiplication"
status: draft
source:
  kind: note
depends_on: [grh_submatrix_mul_bessel_frame]
uses_definitions: [grh_frame_matrix, grh_shape_2, grh_bessel_index, grh_middle_index, grh_split_gram, grh_bessel_frame, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameGram_inv_mul_mul"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "187-190"
  statement_hash: "4556be2b48ed"
  proof_hash: "8553253ab4a5"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`E=\{0,\ldots,\rho-1\}`$, $`D=\{0,\ldots,\rho\}`$, and let $`I_{\mathrm{Bessel}}=E\sqcup(\kappa\sqcup\{z\})\sqcup E`$ be the [Bessel index set](../definitions/grh_bessel_index.md), where $`z`$ is the added middle index. Let $`T`$ be any square matrix over $`A`$ indexed by the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on $`I_{\mathrm{Bessel}}`$ with middle block $`T`$, identity blocks pairing the two copies of $`E`$, and all other blocks zero. Write $`f:D\to I_{\mathrm{Bessel}}`$ for the [Bessel frame](../definitions/grh_bessel_frame.md), sending $`i<\rho`$ to $`i`$ in the first copy of $`E`$ and $`\rho`$ to $`z`$.

Let $`U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*J_Tg=J_T\}`$ be the unitary group, where $`*`$ denotes conjugate transpose. Let $`\mathsf U\subseteq U(J_T)`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md): the matrices that are block upper triangular with identity diagonal blocks for the levels $`i`$ on the first copy of $`E`$, $`\rho`$ on the middle block, and $`2\rho-i`$ on the last copy of $`E`$. For a matrix $`M`$ on $`I_{\mathrm{Bessel}}`$, define $`Z(M)=(J_TM)[f,f]`$, where $`[f,f]`$ selects rows and columns in frame order. For $`g\in U(J_T)`$, put $`C(g)=g[f,f]`$, the [frame submatrix](../definitions/grh_frame_matrix.md) of its underlying matrix. For all $`x,x',\gamma\in U(J_T)`$, if $`x'\in\mathsf U`$ and $`x\in\mathsf U`$, then

```math
Z(x'^{-1}\gamma x)=C(x')^*Z(\gamma)C(x).
```

## Proof

Since $`x'`$ preserves $`J_T`$, one has $`J_Tx'^{-1}=x'^*J_T`$, so $`J_Tx'^{-1}\gamma x=x'^*(J_T\gamma)x`$. For $`g\in\mathsf U`$, the frame columns of $`g`$ vanish outside the frame rows: a non-frame index has level at least $`\rho`$, hence at least the level of every frame index, and such off-diagonal entries of $`g`$ are zero. Therefore selecting frame rows and columns commutes with this product, which gives $`Z(x'^{-1}\gamma x)=C(x')^*Z(\gamma)C(x)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L187-L190)

```lean
lemma frameGram_inv_mul_mul (hx : x ∈ besselU) : T.frameGram (x'⁻¹ * γ * x).1 =
  (frameMatrix x')ᴴ * T.frameGram γ * frameMatrix x
  := by simpa [submatrix_mul_besselFrame hx, ← mul_assoc, ← U.form_mul_inv_eq]
  using congr($(submatrix_mul_besselFrame hx' (T.splitGram * γ.1.1)ᴴ _)ᴴ * _)
```
