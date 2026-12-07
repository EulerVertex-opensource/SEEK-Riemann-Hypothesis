---
type: lemma
title: "Gram Matrix of the Standard Basis of $X_0$ in Class Coordinates"
status: draft
source:
  kind: note
depends_on: [grh_class_coord_eq_from_blocks, grh_class_coord_conj_split_gram]
uses_definitions: [grh_class_coord_x0, grh_lat_middle, grh_index_x0, grh_filling_classes, grh_class_coord, grh_rat_middle, grh_middle_gram, grh_split_gram, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.gram_classCoordX₀"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "98-100"
  statement_hash: "2104e507f076"
  proof_hash: "84db26a38243"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`A=\mathbb A_{E,f}`$ be its ring of finite adeles with the involution induced by CM conjugation. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling over $`E`$ of shape $`\mathfrak s`$. Put $`M=\kappa\sqcup\{z\}`$, with $`z`$ denoting the singleton index. For every $`c\in \mathcal C_S`$, the [double-coset space](../definitions/grh_filling_classes.md) of the finite adelic unitary group of the identity form on $`\kappa`$ by the rational unitary subgroup on the left and the column level $`K_c`$ of $`S`$ on the right, let $`C=B_c^{-1}|_{X_0}\in\mathrm{Mat}_{M,\kappa}(A)`$ be the [standard basis coordinates](../definitions/grh_class_coord_x0.md) of $`X_0`$ in the middle lattice of $`c`$. Its columns are the standard basis vectors of $`X_0`$ in the middle lattice coordinates for $`c`$. With $`L=T^{\mathrm{lat}}_{S,A}\in\mathrm{Mat}_{M,M}(A)`$ the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md), one has

```math
C^{\mathrm H}LC=I_\kappa,
```

where $`\mathrm H`$ denotes conjugate transpose for the involution on $`A`$, and $`I_\kappa`$ is the identity matrix over $`A`$ indexed by $`\kappa`$.

## Proof

Write $`H=\{0,\ldots,\varrho-1\}`$, $`B=H\sqcup(M\sqcup H)`$, and let $`D=B_c^{-1}\in\mathrm{Mat}_{B,B}(A)`$ be the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$. The [standard middle Gram matrix](../definitions/grh_rat_middle.md) is $`R=T_{S,A}=\mathrm{diag}(I_\kappa,-N)`$ by the definition of the [block-diagonal Gram matrix on the middle summand](../definitions/grh_middle_gram.md), where the prime $`N`$ of $`S`$ is viewed in $`A`$. [The pullback of the lattice Gram matrix by the class coordinate matrix](grh_class_coord_conj_split_gram.md) gives

```math
D^{\mathrm H}J_LD=J_R,
```

where $`J_L`$ and $`J_R`$ are the [split Gram matrices](../definitions/grh_split_gram.md) with middle blocks $`L`$ and $`R`$.

Let $`P\in\mathrm{Mat}_{B,\kappa}(A)`$ have as its $`j`$-th column the standard unit vector at the index $`x_j`$, the [copy](../definitions/grh_index_x0.md) of $`j`$ inside the middle summand $`M`$. For any $`B\times B`$ matrix $`Q`$, the $`(i,j)`$ entry of $`P^{\mathrm H}QP`$ is the entry of $`Q`$ at row $`x_i`$ and column $`x_j`$. Indeed, each of the two multiplication sums selects a single index, and conjugation fixes $`0`$ and $`1`$.

By [the block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md), $`D`$ is block diagonal in the three summands $`H,M,H`$, with identity outer blocks and middle block $`[\,C\;e_z\,]`$. Here $`e_z\in A^M`$ has entry $`1`$ at $`z`$ and $`0`$ on $`\kappa`$. Thus $`DP`$ has block rows $`0,C,0`$, since $`P`$ selects precisely the columns of that middle block indexed by $`\kappa`$. By the definitions of the split Gram matrix and of the hyperbolic Gram matrix, the middle block of $`J_L`$ is $`L`$. Multiplying the split Gram identity on the left by $`P^{\mathrm H}`$ and on the right by $`P`$, its left-hand side becomes

```math
(DP)^{\mathrm H}J_L(DP)=C^{\mathrm H}LC.
```

The equality follows because the two zero block rows of $`DP`$ eliminate all terms except the one from the middle block. On the right, $`P^{\mathrm H}J_RP`$ selects the $`\kappa\times\kappa`$ block of the middle matrix $`R`$, which is $`I_\kappa`$. This proves the identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L98-L100)

```lean
lemma gram_classCoordX₀ : (S.classCoordX₀ c)ᴴ * S.latMiddle (𝔸f E) * S.classCoordX₀ c = 1 := by
  simpa [classCoord_eq_fromBlocks,
    splitGram] using! congr(submatrix $(classCoord_conj_splitGram c) 𝔰.indexX₀ 𝔰.indexX₀)
```
