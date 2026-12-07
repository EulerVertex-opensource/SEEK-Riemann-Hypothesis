---
type: lemma
title: "The frame image of a term position in finite adelic coordinates"
status: draft
source:
  kind: note
depends_on: [grh_coe_term_position, grh_frame_image_mul_of_mem_agree_with_one_on]
uses_definitions: [grh_frame_image, grh_term_position, grh_class_coord, grh_filling_classes, grh_filling_class_basis, grh_lat_basis, grh_filling_g_fin, grh_bessel_lattice_basis, grh_to_bessel_h]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameImage_termPosition"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "259-260"
  statement_hash: "b26d74e2641a"
  proof_hash: "c9643c8e31b7"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ and $`\iota:E\to A`$ for its canonical embedding, also applied entrywise to matrices.

Use the basis blocks $`(e_a)_{a=1}^{\varrho}`$, $`(x_i)_{i\in\kappa}`$, $`z`$, and $`(e_a^*)_{a=1}^{\varrho}`$. For a square matrix $`M`$ on these indices, let the [frame image](../definitions/grh_frame_image.md) $`M[\ast,f]`$ select the columns $`e_1,\ldots,e_{\varrho},z`$ in that order. Let $`\gamma\in G_S(E)`$, the unitary group over $`E`$ whose Gram matrix pairs the $`e_a`$ and $`e_a^*`$ by identity blocks and has middle block $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`c,c'\in \mathcal C_S`$, the [double-coset set](../definitions/grh_filling_classes.md) of the standard unitary group on the $`\kappa`$-block over $`A`$ by the image of its $`E`$-points on the left and by the column level $`K_c`$ of $`S`$ on the right.

For each class $`d`$, let $`B_d`$ be the [class basis matrix](../definitions/grh_filling_class_basis.md), the product of the prescribed representative of $`d`$, acting on the $`\kappa`$-block and as the identity on the other blocks, with the finite adelic [lattice basis matrix](../definitions/grh_lat_basis.md) $`B^{\mathrm{lat}}`$ of $`S`$. Put $`C_d=B_d^{-1}`$. If $`P`$ is the underlying matrix of the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',\gamma)`$ in the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$, then, viewing $`\gamma`$ as its underlying matrix,
```math
P[\ast,f]=C_c\,\iota\bigl(\gamma[\ast,f]\bigr).
```
Both sides are matrices over $`A`$ with rows indexed by the whole basis and columns indexed by $`\{0,\ldots,\varrho\}`$.

## Proof

By [the finite adelic matrix of a term position](grh_coe_term_position.md), passing from invertible matrices to their underlying matrices gives
```math
P=B_c^{-1}\,\iota(\gamma)\,B_{c'}.
```
The general linear group map in that lemma applies $`\iota`$ entrywise, and the [class coordinate matrix](../definitions/grh_class_coord.md) is the underlying matrix of $`B_c^{-1}`$.

Write $`p=\bar\pi\in A^\times`$ for the conjugate generator of $`S`$ and let $`\bar p`$ be its conjugate. By the definition of the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md), the matrix $`B^{\mathrm{lat}}=B^{\mathrm{lat}}(p)`$ is the identity with the $`x_{k_0}`$ column replaced by the coordinate column of $`(\bar p)^{-1}x_{k_0}+(p\bar p)^{-1}z`$. It therefore fixes each of $`e_1,\ldots,e_{\varrho},z`$. The [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ acts by the chosen representative of $`c'`$ on the $`\kappa`$-block and by the identity on all other blocks, so it also fixes each of those vectors. Their product $`B_{c'}`$ thus fixes the frame pointwise, and so [right multiplication](grh_frame_image_mul_of_mem_agree_with_one_on.md) by $`B_{c'}`$ preserves the frame columns.

For each frame vector $`f`$, the column of $`P`$ indexed by $`f`$ is
```math
Pf=B_c^{-1}\,\iota(\gamma)\,B_{c'}f=C_c\,\iota(\gamma)f.
```
Since $`f`$ is a standard basis vector, $`\iota(\gamma)f`$ is the entrywise image under $`\iota`$ of the corresponding column of $`\gamma`$. Collecting these columns in frame order gives the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L259-L260)

```lean
lemma frameImage_termPosition : frameImage (S.termPosition c c' γ) = S.classCoord c * finAdeleMat
  (frameImage γ.1.1) := coe_termPosition c .. ▸ frameImage_mul_of_mem_agreeWithOneOn (by simp) _
```
