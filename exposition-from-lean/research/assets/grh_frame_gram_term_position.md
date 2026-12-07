---
type: lemma
title: "Frame Gram matrix of a term position"
status: draft
source:
  kind: note
depends_on: [grh_frame_image_term_position, grh_frame_gram_eq_frame_image, grh_class_coord_conj_split_gram, grh_map_split_gram_rat_middle]
uses_definitions: [grh_lat_middle, grh_term_position, grh_frame_products, grh_class_coord, grh_cm_type_2, grh_filling_classes, grh_rat_middle, grh_rat_to_fin, grh_bessel_index, grh_form_frame_gram, grh_split_gram, grh_bessel_frame, grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.frameGram_termPosition"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "262-266"
  statement_hash: "7916ac66293c"
  proof_hash: "5e586dc7d66b"
---

## Statement

Let $`E`$ be a field equipped with a [CM type](../definitions/grh_cm_type_2.md), let $`\mathfrak{s}`$ be a shape, and let $`S`$ be a filling datum for $`E`$ and $`\mathfrak{s}`$. For every $`c,c'\in \mathcal C_S`$, the set of [classes](../definitions/grh_filling_classes.md), and every $`\gamma\in G_S(E)=U(J_{T_{S,E}})(E)`$, the unitary group over $`E`$ of the [split Gram matrix](../definitions/grh_split_gram.md) $`J_{T_{S,E}}`$ on the Bessel index set, with $`\varrho`$ hyperbolic pairs and the [standard middle Gram matrix](../definitions/grh_rat_middle.md) $`T_{S,E}`$ as its middle block, put
```math
t=h_c^{-1}\gamma_fh_{c'},
```
where $`\gamma\mapsto\gamma_f`$ is the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md) and $`h_d`$ denotes the image of the chosen representative of class $`d`$ in the finite adelic unitary group in lattice coordinates, as in the [term-position definition](../definitions/grh_term_position.md). Let $`\iota:E\to\mathbb A_{E,f}`$ be the canonical embedding into the finite adele ring, and write $`\iota_*M`$ for entrywise application of $`\iota`$ to a matrix. Then, with $`T^{\mathrm{lat}}=T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$ the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md),
```math
Z_{T^{\mathrm{lat}}}(t)
=\iota_*\bigl(Z(\gamma)\bigr).
```
Here $`Z(\gamma)=Z_{T_{S,E}}(\gamma)`$ is the [frame product matrix](../definitions/grh_frame_products.md). For a form $`T`$ and a matrix $`g`$ indexed by the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, the [frame Gram matrix](../definitions/grh_form_frame_gram.md) is
```math
Z_T(g)_{ij}
=(J_T\,g)_{f_{\mathfrak{s}}(i),f_{\mathfrak{s}}(j)},
\qquad i,j\in\{0,\ldots,\varrho\},
```
where $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) and $`f_{\mathfrak s}`$ is the [Bessel frame](../definitions/grh_bessel_frame.md).

## Proof

Write $`A=\mathbb A_{E,f}`$, $`C=B_c^{-1}`$ for the [class coordinate matrix](../definitions/grh_class_coord.md), $`J_L=J_{T^{\mathrm{lat}}}`$, and $`J_R=J_{T_{S,E}}`$. Let $`F_E=1[\ast,f]`$ be the [frame image](../definitions/grh_frame_image.md) of the identity over $`E`$, let $`F=\iota_*F_E=1[\ast,f]`$ over $`A`$, and put $`X=\iota_*(\gamma[\ast,f])`$. Thus these frame images select the columns indexed by $`f_{\mathfrak{s}}`$. Superscript $`H`$ denotes conjugate transpose.

[The frame image of a term position](grh_frame_image_term_position.md) gives
```math
t[\ast,f]=CX.
```
It also implies $`CF=F`$: apply it with $`\gamma=1`$ and $`c'=c`$. Since $`\gamma\mapsto\gamma_f`$ is a group homomorphism, the defining expression for this term position is $`h_c^{-1}1h_c=1`$. Taking conjugate transposes therefore gives $`F^HC^H=F^H`$.

By [the pullback of the lattice Gram matrix by the class coordinate matrix](grh_class_coord_conj_split_gram.md) and [the preservation of the split Gram matrix under entrywise ring maps](grh_map_split_gram_rat_middle.md),
```math
C^HJ_LC=J_{T_{S,A}}=\iota_*J_R.
```
Now apply [the expression of the frame Gram matrix through frame images](grh_frame_gram_eq_frame_image.md) and associate the matrix products:
```math
\begin{aligned}
Z_{T^{\mathrm{lat}}}(t)
&=F^HJ_LCX\\
&=F^HC^HJ_LCX\\
&=F^H(\iota_*J_R)X\\
&=\iota_*\bigl(F_E^HJ_R\,\gamma[\ast,f]\bigr)\\
&=\iota_*\bigl(Z_{T_{S,E}}(\gamma)\bigr).
\end{aligned}
```
For the penultimate equality, entrywise application of the ring homomorphism $`\iota`$ preserves matrix multiplication. Moreover, $`F_E`$ consists of identity-matrix columns, so its entries are zero or one and $`F^H=\iota_*(F_E^H)`$. The final equality is again [the expression of the frame Gram matrix through frame images](grh_frame_gram_eq_frame_image.md). The definition of $`Z(\gamma)`$ gives the claimed result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L262-L266)

```lean
lemma frameGram_termPosition : (S.latMiddle _).frameGram (S.termPosition c c' γ) =
  finAdeleMat (S.frameProducts γ) := by
  simp [frameGram_eq_frameImage, frameImage_termPosition, ← classCoord_conj_splitGram c,
    ← Matrix.mul_assoc, map_splitGram_ratMiddle, -splitGram]
  congr; simp [classCoord, ← ext_iff]
```
