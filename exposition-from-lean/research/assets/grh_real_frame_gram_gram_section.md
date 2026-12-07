---
type: lemma
title: "The Gram section recovers the frame matrix on the open cell"
status: draft
source:
  kind: note
depends_on: [grh_coe_gram_section, grh_frame_cols_gram_section_matrix]
uses_definitions: [grh_real_frame_gram, grh_gram_section, grh_shape_j1, grh_shape_open_cell, grh_section_matrix, grh_form_frame_gram, grh_section_coeff, grh_section_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realFrameGram_gramSection"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "61-62"
  statement_hash: "be7fb734aaed"
  proof_hash: "47903ac93ba0"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. Let $`J_{T_1}`$ be the [Hermitian Gram matrix](../definitions/grh_shape_j1.md) with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, the identity block on $`X_0`$ indexed by $`\kappa`$, and the block $`-1`$ on $`z`$. Write $`G_1`$ for its complex unitary group and $`F`$ for the matrix with columns $`(e_1,\ldots,e_\varrho,z)`$. For $`g\in G_1`$, its [frame Gram matrix](../definitions/grh_real_frame_gram.md) is $`Z_{\mathfrak s}(g)=F^*J_{T_1}gF`$, where the superscript $`*`$ denotes conjugate transpose.

For every $`Z\in M_n(\mathbb C)`$ with $`\det Z\ne 0`$ and $`|(Z^{-1})_{nn}|<1`$, the [Gram section](../definitions/grh_gram_section.md) $`\gamma_Z\in G_1`$ satisfies
```math
Z_{\mathfrak s}(\gamma_Z)=Z.
```

## Proof

Fix a shape and a matrix $`Z`$ satisfying the stated conditions. These conditions say precisely that $`Z`$ lies in the [open cell](../definitions/grh_shape_open_cell.md) $`\mathbb D_{\mathfrak s}`$, so the [description of the underlying matrix of the Gram section on the open cell](grh_coe_gram_section.md) identifies the underlying matrix of $`\gamma_Z`$ with the [section matrix](../definitions/grh_section_matrix.md) $`M=\gamma_{Z,Z^*,s}`$, where $`s`$ is the default scalar at $`W=Z^*`$. By the definition of the [frame submatrix](../definitions/grh_form_frame_gram.md), the $`(i,j)`$ entry of the frame Gram matrix is the entry of $`J_{T_1}M`$ in the row indexed by the $`i`$th frame vector and the column indexed by the $`j`$th frame vector. Since the columns of $`F`$ are standard coordinate vectors, these entries are exactly those of $`F^*J_{T_1}MF`$.

To verify the identity of [the mixed Gram matrix of the frame and its section image](grh_frame_cols_gram_section_matrix.md), let $`F'`$ have columns $`(e_1^*,\ldots,e_\varrho^*,x_{k_0})`$, where $`x_{k_0}`$ is the chosen coordinate vector of $`X_0`$. Set $`Y=\Upsilon(Z,Z^*)`$, the [section coefficient matrix](../definitions/grh_section_coeff.md), and let $`D=\mathrm{diag}(1,\ldots,1,s)`$ be the diagonal matrix in the [section frame](../definitions/grh_section_frame.md). The section frame is $`S=\gamma_{Z,Z^*,s}\mathbf f=(FY+F'D)Z`$. In the section matrix, the correction multiplying $`F^*`$ on the right is $`S-F`$, and the other correction multiplies $`(F')^*`$ on the right. The two column lists consist of distinct coordinate vectors and are disjoint, so $`F^*F=I_n`$ and $`(F')^*F=0`$. It follows that $`MF=F+(S-F)=S`$.

Let $`E`$ be the diagonal projection onto the last coordinate of $`\mathbb C^n`$ and put $`P=I_n-E`$. The hyperbolic pairings and the value $`-1`$ on $`z`$ give $`F^*J_{T_1}F=-E`$ and $`F^*J_{T_1}F'=P`$. In the [section coefficient matrix](../definitions/grh_section_coeff.md), the first two terms give $`P-I_n=-E`$, and the remaining term has left factor $`P`$. Thus $`EY=-E`$. Also $`PD=P`$ by the definition of $`D`$. Consequently,
```math
F^*J_{T_1}MF=F^*J_{T_1}S=(-EY+PD)Z=(E+P)Z=Z.
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L61-L62)

```lean
/-- For Z in Ω, the element γ_Z of G₁ has frame matrix Z(γ_Z) = Z. -/
lemma realFrameGram_gramSection : realFrameGram (gramSection Z) =
  Z := by simpa [coe_gramSection h] using frameCols_gram_sectionMatrix (Z := Z)
```
