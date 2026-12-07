---
type: lemma
title: "Matrix parametrization of the frame-fixing Bessel unipotent subgroup"
status: draft
source:
  kind: note
depends_on: [grh_unipotent_of_mem_bessel_u0, grh_exists_embed_h_eq_of_fix_frame_cols]
uses_definitions: [grh_unipotent_of, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_besselU0_iff_unipotentOf"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "228-231"
  statement_hash: "a09928403f7a"
  proof_hash: "466d78c30716"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Write $`I=\{0,\ldots,\varrho-1\}`$, with $`I=\varnothing`$ when $`\varrho=0`$. Use the split basis consisting of $`(e_i)_{i\in I}`$, the basis $`(x_k)_{k\in\kappa}`$ of $`X_0`$ together with $`z`$, and $`(e_i^*)_{i\in I}`$. Let $`G_1`$ be the complex unitary group for the Hermitian form in which the $`e_i`$ and $`e_j^*`$ pair by $`\delta_{ij}`$, each of those two families spans a totally isotropic subspace, and the middle summand $`X_0\oplus\mathbb C z`$ is orthogonal to the hyperbolic summand and has Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$.

Assign levels $`i`$ to $`e_i`$, $`\varrho`$ to every middle basis vector, and $`2\varrho-i`$ to $`e_i^*`$. Let $`\mathsf U^0`$ be the subgroup of $`G_1`$ whose matrix entries agree with the identity whenever the row level is at least the column level and whose elements fix each $`e_i`$ and $`z`$. Let $`X,W,D`$ be the matrices whose columns are, respectively, the $`e_i`$, the $`x_k`$, and the $`e_i^*`$. For $`B=(b_{ij})\in\mathbb R^{I\times I}`$, let $`\mathrm{sk}(B)`$ be the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) with $`\mathrm{sk}(B)_{ii}=\mathrm{i}b_{ii}`$ and, for $`i\ne j`$,
```math
\mathrm{sk}(B)_{ij}=\frac{(1+\mathrm{i})b_{ij}-(1-\mathrm{i})b_{ji}}{\sqrt{2}}.
```
Writing $`H`$ for conjugate transpose, let $`u(A,B)`$ be the [unipotent isometry](../definitions/grh_unipotent_of.md) with matrix
```math
 u(A,B)=1+XAW^H-WA^HD^H+X\bigl(\mathrm{sk}(B)-\tfrac12 AA^H\bigr)D^H.
```
Then for every $`g\in G_1`$,
```math
 g\in\mathsf U^0\quad\Longleftrightarrow\quad
 \exists A\in\mathbb C^{I\times\kappa}\;\exists B\in\mathbb R^{I\times I}\quad g=u(A,B).
```

## Proof

Every $`u(A,B)`$ belongs to $`\mathsf U^0`$ by the [membership lemma for the parameterized isometry](grh_unipotent_of_mem_bessel_u0.md). Conversely, let $`g\in\mathsf U^0`$. Since $`\mathsf U^0`$ is a subgroup, $`g^{-1}\in\mathsf U^0`$ and therefore fixes each $`e_i`$ and $`z`$. Apply the [frame-fixing reduction](grh_exists_embed_h_eq_of_fix_frame_cols.md) to $`g^{-1}`$ to obtain $`A,B`$ and a unitary $`h`$ on $`X_0`$ such that $`g^{-1}u(A,B)`$ acts as $`h`$ on $`X_0`$ and fixes every $`e_i`$, $`e_i^*`$ and $`z`$. Both factors belong to $`\mathsf U^0`$, so their product does as well. All the $`x_k`$ have the same level, so the $`X_0`$-to-$`X_0`$ block of the product is the identity by the defining entry condition. This block is $`h`$, so the product is the identity and $`g=u(A,B)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L228-L231)

```lean
lemma mem_besselU0_iff_unipotentOf : u ∈ besselU0 ↔ ∃ q, u = unipotentOf q :=
  ⟨(fun H ↦ (exists_embedH_eq_of_fix_frameCols (by simp_all [-inv_mem_iff]; grind)).imp fun q ⟨_,
  e⟩ ↦ inv_mul_eq_one.1 (e ▸ by ext : 2; simpa [e] using mul_mem H (unipotentOf_mem_besselU0 q))) ∘
  inv_mem, by grind [unipotentOf_mem_besselU0]⟩
```
