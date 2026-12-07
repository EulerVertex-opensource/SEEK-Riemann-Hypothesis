---
type: lemma
title: "Gram rows of the last columns in the paired Bessel frame"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_pair, grh_shape_top, grh_z_form_pair, grh_link_matrix, grh_split_gram, grh_bessel_frame, grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.framePair_last_eq_zFormPair_mul"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "72-74"
  statement_hash: "16fe9660508e"
  proof_hash: "c300510bc86e"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`R`$ be a commutative ring with involution. Write $`M=\kappa\sqcup\{z\}`$ for the middle index set and $`I=\{0,\ldots,\rho-1\}\sqcup(M\sqcup\{0,\ldots,\rho-1\})`$ for the full basis index set. For any $`T\in R^{M\times M}`$, let $`J=J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) on $`I`$ with middle block $`T`$, identity blocks pairing the first and last summands, and all other blocks zero. Let $`k\in\mathrm{GL}_I(R)`$ satisfy $`k^*Jk=J`$, where $`*`$ denotes conjugate transpose.

Let $`F\in R^{I\times\{0,\ldots,\rho\}}`$ be the standard frame matrix with columns $`(e_1,\ldots,e_\rho,e_z)`$, where the first $`\rho`$ columns are the coordinate vectors of the first summand. Let $`C`$ be the submatrix of $`[F\mid kF]`$ obtained by retaining all rows and selecting column $`\rho`$ in each of the two frame blocks, in order. Let $`P\in R^{M\times I}`$ be the middle-coordinate projection, and let $`t=(T_{z,m})_{m\in M}`$ be the $`z`$-row of $`T`$. Then, as matrices with rows indexed by two ordered copies of a singleton and columns indexed by $`I`$,

```math
C^*J=\begin{pmatrix}t&0\\0&t\end{pmatrix}\begin{pmatrix}P\\Pk^{-1}\end{pmatrix}.
```

The block diagonal matrix is the [doubled](../definitions/grh_z_form_pair.md) $`z`$-row $`\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$ and the stacked matrix is the [link matrix](../definitions/grh_link_matrix.md) $`L_k`$.

## Proof

By the definition of the [Bessel frame](../definitions/grh_bessel_frame.md), its last position $`\rho`$ indexes the basis vector $`e_z`$. The [frame image](../definitions/grh_frame_image.md) of a matrix takes its columns at the frame indices. Thus the selected column from the identity block of the [frame pair](../definitions/grh_frame_pair.md) $`(f\mid kf)`$ is $`e_z`$, and the selected column from the block for $`k`$ is $`ke_z`$. Consequently $`C^*J`$ has first row $`e_z^*J`$ and second row $`e_z^*k^*J`$.

Since $`e_z`$ is a coordinate vector, $`e_z^*J`$ is the $`z`$-row of $`J`$. The middle block of $`J`$ is $`T`$ and the blocks joining middle rows to either outer summand are zero. Hence $`e_z^*J=tP`$. Right multiplication of $`k^*Jk=J`$ by $`k^{-1}`$ gives $`k^*J=Jk^{-1}`$, the intertwining identity. The second row is therefore $`e_z^*Jk^{-1}=tPk^{-1}`$.

By the definition of $`L_k`$, its first block consists of the middle rows of the identity and its second block consists of the middle rows of $`k^{-1}`$. These are $`P`$ and $`Pk^{-1}`$, respectively. Multiplication on the left by $`\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$, which places $`t`$ on each diagonal block and zeros on the off-diagonal blocks, gives the two rows $`tP`$ and $`tPk^{-1}`$ in the same order. This proves the matrix equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L72-L74)

```lean
lemma framePair_last_eq_zFormPair_mul (k : T.G) :
  ((framePair k).submatrix id (.map (fun _ ↦ 𝔰.top) fun _ ↦ 𝔰.top))ᴴ * T.splitGram = zFormPair T *
  linkMatrix k := by have := U.form_mul_inv_eq k; simp_all [← ext_iff, Shape.Form.splitGram.eq_1]
```
