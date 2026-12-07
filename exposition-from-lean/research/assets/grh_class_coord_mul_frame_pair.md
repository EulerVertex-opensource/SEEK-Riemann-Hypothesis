---
type: lemma
title: "The frame pair in finite adelic class coordinates"
status: draft
source:
  kind: note
depends_on: [grh_frame_image_term_position, grh_class_coord_eq_from_blocks, grh_bessel_frame_cast_succ]
uses_definitions: [grh_class_coord, grh_frame_pair, grh_term_position, grh_filling_2, grh_filling_class_basis, grh_filling_classes, grh_rat_to_fin, grh_lat_middle_gram, grh_class_coord_x0, grh_frame_image, grh_fin_adele_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoord_mul_framePair"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "136-138"
  statement_hash: "ef4d30fa6d30"
  proof_hash: "0edeea64985a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, with all its data and required properties. Write $`A=\mathbb A_{E,f}`$ for the ring of finite adeles, and let $`\iota`$ denote the entrywise embedding of matrices over $`E`$ into matrices over $`A`$.

Write $`I=\{0,\ldots,\rho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\rho-1\})`$ for the row index set. Let $`F_R`$ be the matrix of standard coordinate columns indexed, in order, by the first copy of $`\{0,\ldots,\rho-1\}`$ and then by $`z`$, over $`R=E`$ or $`R=A`$. Thus the [frame pair](../definitions/grh_frame_pair.md) of a unitary matrix $`g`$ over $`R`$ is $`(f\mid gf)=[F_R\mid gF_R]`$, with columns indexed by two copies of $`\{0,\ldots,\rho\}`$.

For every $`\gamma\in G_S(E)`$ and every $`c',c\in \mathcal C_S`$, let $`B_c^{-1}`$ be the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$, the inverse of the [class basis matrix](../definitions/grh_filling_class_basis.md) $`B_c`$, and put $`P=\mathrm{pos}_S(c,c',\gamma)=h_c^{-1}\gamma_fh_{c'}`$, the [term position](../definitions/grh_term_position.md). Here $`G_S(E)`$ is the unitary group over $`E`$ for the $`\rho`$ hyperbolic pairs and the middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, with $`N`$ the prime of $`S`$. The [class set](../definitions/grh_filling_classes.md) $`\mathcal C_S`$ is $`\Gamma_f\backslash U(I_\kappa)(A)/K_c`$, where $`K_c`$ is the column level of $`S`$ and $`\Gamma_f`$ is the finite adelic image of $`U(I_\kappa)(E)`$. Each $`h_d`$ is the image in $`G^{\mathrm{lat}}_f`$ of the chosen representative of $`d`$, and $`\gamma\mapsto\gamma_f`$ is the [map](../definitions/grh_rat_to_fin.md) sending a rational unitary element to its finite adelic matrix in the lattice basis. In particular, $`P`$ lies in $`G^{\mathrm{lat}}_f`$, the unitary group over $`A`$ for the same hyperbolic blocks and the [lattice middle Gram matrix](../definitions/grh_lat_middle_gram.md).

Then the following equality holds over $`A`$, with rows indexed by $`I`$ and columns indexed by the two copies of $`\{0,\ldots,\rho\}`$:

```math
B_c^{-1}\,\iota\bigl((f\mid\gamma f)\bigr)
=(f\mid Pf).
```

## Proof

By [the block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md), the outer diagonal blocks of $`B_c^{-1}`$ are identities on the two copies of $`\{0,\ldots,\rho-1\}`$, and the off-diagonal blocks connecting either copy to the other summands are zero. The middle block has its $`\kappa`$-columns given by the [standard basis coordinates](../definitions/grh_class_coord_x0.md) of $`X_0`$ in the middle lattice $`B_c^{-1}|_{X_0}`$ and its $`z`$-column equal to the middle coordinate vector at $`z`$, with zero entries on $`\kappa`$ and entry $`1`$ at $`z`$.

Multiplication by $`B_c^{-1}`$ sends each standard coordinate vector to the corresponding column of $`B_c^{-1}`$. Consequently, it fixes the coordinate vectors in the first copy of $`\{0,\ldots,\rho-1\}`$ and the coordinate vector at $`z`$. By [the description of the Bessel frame on the first](grh_bessel_frame_cast_succ.md) $`\varrho`$ positions and its value $`z`$ at the last position, these are exactly the columns of $`F_A`$. Hence $`B_c^{-1}F_A=F_A`$. The canonical map preserves $`0`$ and $`1`$, so $`\iota(F_E)=F_A`$.

For a matrix $`g`$, the matrix $`gF_R`$ selects the columns of $`g`$ at the frame indices, which is precisely the [frame image](../definitions/grh_frame_image.md) $`g[\ast,f]`$. Applying [the frame image of a term position](grh_frame_image_term_position.md) at $`c,c',\gamma`$ therefore gives

```math
PF_A=B_c^{-1}\,\iota(\gamma F_E).
```

The entrywise map commutes with horizontal concatenation, and left multiplication acts separately on the columns of each block. The two block identities now give

```math
B_c^{-1}\,\iota\bigl([F_E\mid\gamma F_E]\bigr)
=[B_c^{-1}F_A\mid B_c^{-1}\,\iota(\gamma F_E)]
=[F_A\mid PF_A].
```

By the definition of the frame pair, the last matrix is $`(f\mid Pf)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L136-L138)

```lean
lemma classCoord_mul_framePair {c} : S.classCoord c * finAdeleMat (framePair γ) =
  framePair (S.termPosition c c' γ) := by
  simp [← ext_iff, ↓frameImage_termPosition, classCoord_eq_fromBlocks, forall_fin_succ']
```
