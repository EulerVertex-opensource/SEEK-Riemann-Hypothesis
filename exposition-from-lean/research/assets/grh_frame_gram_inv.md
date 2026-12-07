---
type: lemma
title: "The frame Gram matrix of an inverse is the conjugate transpose"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_form_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameGram_inv"
  module: "Lib.DiscreteSeries.Bruhat.EichlerMaps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/EichlerMaps.lean"
  lines: "47-48"
  statement_hash: "c00d82422480"
  proof_hash: "d445e3ba954c"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`[r]=\{0,\ldots,r-1\}`$, let $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, and let $`I_{\mathrm{Bessel}}=[\varrho]\sqcup I_{\mathrm{mid}}\sqcup[\varrho]`$, with the two outer copies distinguished. For an $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix $`T`$ over $`A`$, let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md), the $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrix with block form

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix},
```

where $`I_\varrho`$ is the identity matrix on $`[\varrho]`$. Let $`\gamma\in U(J_T)`$, the group of invertible $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrices over $`A`$ satisfying $`\gamma^H J_T\gamma=J_T`$, where $`H`$ denotes conjugate transpose. Assume that $`J_T`$ is Hermitian and invertible. Let $`f\colon[\varrho+1]\to I_{\mathrm{Bessel}}`$ list the first copy of $`[\varrho]`$ in order, followed by the middle index $`z`$. For any $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrix $`g`$, let $`Z_T(g)`$ be the [frame Gram matrix](../definitions/grh_form_frame_gram.md), given by $`Z_T(g)_{ab}=(J_Tg)_{f(a),f(b)}`$ for $`a,b\in[\varrho+1]`$. Then

```math
Z_T(\gamma^{-1})=Z_T(\gamma)^H.
```

## Proof

Since $`\gamma^HJ_T\gamma=J_T`$ and $`J_T^H=J_T`$, we have $`(J_T\gamma)^H=\gamma^HJ_T=J_T\gamma^{-1}`$. Taking the frame entries gives $`Z_T(\gamma^{-1})_{ab}=\overline{(J_T\gamma)_{f(b),f(a)}}=\overline{Z_T(\gamma)_{ba}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/EichlerMaps.lean#L47-L48)

```lean
@[simp] lemma Filling.frameGram_inv [h : IsHermUnit T.splitGram] : T.frameGram ↑γ⁻¹ =
  (T.frameGram γ)ᴴ := by simp [h.1, ← U.form_mul_inv_eq]
```
