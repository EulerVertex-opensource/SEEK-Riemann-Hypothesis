---
type: lemma
title: "Unipotent reduction of a frame-fixing isometry to the embedded unitary group"
status: draft
source:
  kind: note
depends_on: [grh_exists_to_bessel_h_eq, grh_mem_floor_group, grh_unipotent_of_mem_bessel_u0]
uses_definitions: [grh_frame_cols, grh_unipotent_of, grh_embed_h, grh_dual_cols, grh_skew_of_real, grh_skew_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_embedH_eq_of_fix_frameCols"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "223-226"
  statement_hash: "e673b2d3ab39"
  proof_hash: "f67f072fa0e3"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`I_\rho=\{1,\ldots,\rho\}`$, which is empty when $`\rho=0`$. In the complex space with basis $`(e_j)_{j\in I_\rho},(x_\alpha)_{\alpha\in\kappa},z,(e_j^*)_{j\in I_\rho}`$, let $`X_0`$ be the span of the $`x_\alpha`$. Let $`J_{T_1}`$ be the Gram matrix pairing $`e_j`$ with $`e_k^*`$ by $`\delta_{jk}`$, with identity Gram matrix on $`X_0`$, with $`z`$ of norm square $`-1`$, and with all other pairings zero except those determined by Hermitian symmetry. Let $`G_1=\{g\in\mathrm{GL}(V):g^*J_{T_1}g=J_{T_1}\}`$, where $`V`$ is this space and a matrix superscript $`*`$ denotes conjugate transpose.

Write $`X,W,D`$ for the matrices with columns $`e_j,x_\alpha,e_j^*`$, respectively. For $`q=(a,b)\in\mathbb C^{I_\rho\times\kappa}\times\mathbb R^{I_\rho\times I_\rho}`$ define

```math
u(q)=I+XaW^*-Wa^*D^*+X\bigl(\mathrm{sk}(b)-\tfrac12 aa^*\bigr)D^*,\qquad
\mathrm{sk}(b)_{jk}=\frac{(1+\mathrm i)b_{jk}-(1-\mathrm i)b_{kj}}{\begin{cases}2&j=k,\\\sqrt 2&j\ne k.\end{cases}}
```

Here $`u(q)`$ is the [unipotent isometry](../definitions/grh_unipotent_of.md) in $`G_1`$ with parameters $`q`$, and $`\mathrm{sk}(b)`$ is the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) of $`b`$. For $`h\in U(X_0)`$, the unitary group of the identity form on $`\mathbb C^\kappa`$, let the [embedding](../definitions/grh_embed_h.md) $`\iota_{\mathfrak s,1}(h)`$ act as $`h`$ on $`X_0`$ and fix each $`e_j,e_j^*`$ and $`z`$.

If $`s\in G_1`$ fixes every column of the [frame matrix](../definitions/grh_frame_cols.md) $`F=[e_1,\ldots,e_\rho,z]`$, then there exist $`q\in\mathbb C^{I_\rho\times\kappa}\times\mathbb R^{I_\rho\times I_\rho}`$ and $`h\in U(X_0)`$ such that

```math
s\,u(q)=\iota_{\mathfrak s,1}(h).
```

## Proof

Since $`s^{-1}`$ fixes each $`e_j`$ and $`z`$ and preserves the form, the pairings with $`z`$ and with the $`e_j`$ show that $`s^{-1}D=D+XM+WN`$ for some matrices $`M`$ and $`N`$, and isotropy of these columns gives $`M+M^*+N^*N=0`$. By the isotropy identity, $`K=M+\tfrac12N^*N=\tfrac12(M-M^*)`$ is skew-Hermitian. Take $`b=\mathrm{sc}(K)`$ using the [real coordinate map](../definitions/grh_skew_coords.md). On the diagonal $`K_{jj}`$ is purely imaginary, so $`\mathrm i b_{jj}=\mathrm i\mathrm{Im}K_{jj}=K_{jj}`$. For $`j\ne k`$, write $`K_{jk}=x+\mathrm i y`$. Then $`K_{kj}=-x+\mathrm i y`$, so $`b_{jk}=(x+y)/\sqrt2`$ and $`b_{kj}=(-x+y)/\sqrt2`$. Substituting into the formula for $`\mathrm{sk}(b)_{jk}`$ gives $`x+\mathrm i y`$. Thus $`\mathrm{sk}(b)=K`$ entrywise, also when $`I_\rho`$ is empty. With $`a=-N^*`$ and $`q=(a,b)`$, the formula for $`u(q)`$ gives $`u(q)D=D+WN+XM=s^{-1}D`$, while $`u(q)`$ fixes each $`e_j`$ and $`z`$. Hence $`s\,u(q)`$ fixes every $`e_j`$, $`e_j^*`$ and $`z`$, so it preserves their orthogonal complement $`X_0`$ and acts there by some $`h\in U(X_0)`$, that is, $`s\,u(q)=\iota_{\mathfrak s,1}(h)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L223-L226)

```lean
lemma exists_embedH_eq_of_fix_frameCols (H : s.1.1 * 𝔰.frameCols = 𝔰.frameCols) : ∃ q h,
  s * unipotentOf q = embedH h := (@exists_mul_unipotentOf_dualCols_eq _ s 𝔰.dualCols
  (by simp [↓H]) (by simp)).imp fun q _ ↦ have := (unipotentOf_mem_besselU0 q).2
  exists_toBesselH_eq (by simp_all [mem_floorGroup, -val_unipotentOf_coe])
```
