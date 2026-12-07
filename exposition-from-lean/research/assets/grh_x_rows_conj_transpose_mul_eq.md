---
type: lemma
title: "Middle-coordinate pairing identity for two orthogonal frames"
status: draft
source:
  kind: note
depends_on: [grh_frame_pair_last_eq_z_form_pair_mul]
uses_definitions: [grh_shape_2, grh_shape_form, grh_bessel_index, grh_isotropic_frame_pair, grh_z_form_pair, grh_link_matrix, grh_frame_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.xRows_conjTranspose_mul_eq"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "425-429"
  statement_hash: "e67d04729f5c"
  proof_hash: "9a931cb3e730"
---

## Statement

Let $`R`$ be a commutative ring with involution, and write $`A^*`$ for the conjugate transpose of a matrix $`A`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Set $`I=\{0,\dots,\varrho-1\}`$, $`M=\kappa\sqcup\{\bullet\}`$, and $`B=I\sqcup(M\sqcup I)`$. Use the ordered row blocks $`I,M,I`$ on $`B`$, denoted by $`+,M,-`$. Let $`e_a`$ be the coordinate vector at $`a`$ in the first block and let $`z`$ be the coordinate vector at $`\bullet`$ in the middle block. Let $`F`$ be the matrix with columns $`f=(e_0,\ldots,e_{\varrho-1},z)`$, indexed by $`\{0,\dots,\varrho\}`$.

Let $`T`$ be any $`M\times M`$ matrix over $`R`$ and set

```math
J=\begin{pmatrix}0&0&1_I\\0&T&0\\1_I&0&0\end{pmatrix},
```

where $`1_I`$ is the identity matrix on $`I`$. Take $`k\in\mathrm{GL}_B(R)`$ with $`k^*Jk=J`$. Let $`\sigma`$ be any index set and let $`n`$ be a $`B\times\sigma`$ matrix over $`R`$, with row blocks $`n_+,n_M,n_-`$. Write $`K=kF`$ and denote its middle row block by $`(kf)_{\mathrm{mid}}`$, the [middle coordinates of the frame image](../definitions/grh_frame_middle.md). Define $`Z(k)`$ by $`Z(k)_{ij}=(Jk)_{f_i,f_j}`$, where the subscripts $`f_i,f_j`$ refer to the coordinate indices of the corresponding frame vectors. Write $`Z_X`$ for the first $`\varrho`$ rows of $`Z(k)`$, with all columns retained.

Let $`P=(f_X\mid kf_X)`$ be the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md), the matrix with columns $`(e_a)_{a\in I}`$ followed by $`(ke_a)_{a\in I}`$. Let $`L_k`$ be the [matrix](../definitions/grh_link_matrix.md) of the map $`v\mapsto(v_M,(k^{-1}v)_M)`$, and let $`D=\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$ be the [block-diagonal pair](../definitions/grh_z_form_pair.md) of the row $`T_{z\bullet}`$ of $`T`$ indexed by $`\bullet`$. If $`P^*Jn=0`$ and $`DL_kn=0`$, then

```math
Z_X^*(-n_+)=(kf)_{\mathrm{mid}}^*Tn_M.
```

## Proof

The first hypothesis gives $`e_a^*Jn=0`$ and $`(ke_a)^*Jn=0`$ for each $`a\in I`$. The first row block of $`Jn`$ is $`n_-`$, so the equations $`e_a^*Jn=0`$ give $`n_-=0`$. The equations $`(ke_a)^*Jn=0`$ give the first $`\varrho`$ rows of $`K^*Jn=0`$.

[The Gram-row identity for the last columns of the paired frame](grh_frame_pair_last_eq_z_form_pair_mul.md) identifies the matrix with rows $`z^*J`$ and $`(kz)^*J`$ with $`DL_k`$. In block coordinates, $`z^*Jv=T_{z\bullet}v_M`$ for any vector $`v`$ indexed by $`B`$. Also $`k^*J=Jk^{-1}`$ by right multiplication of $`k^*Jk=J`$ by $`k^{-1}`$, so $`(kz)^*Jv=z^*Jk^{-1}v=T_{z\bullet}(k^{-1}v)_M`$. Applying these two row identities to each column of $`n`$, the hypothesis $`DL_kn=0`$ yields $`(kz)^*Jn=0`$. This is the last row of $`K^*Jn`$, so $`K^*Jn=0`$.

Write $`K_+`$ and $`K_-`$ for the first and last row blocks of $`K`$. By the definition of the frame submatrix, the first $`\varrho`$ rows of $`Z(k)`$ are the first row block of $`JkF`$. The displayed form of $`J`$ gives $`Z_X=K_-`$. Now block multiplication yields

```math
0=K^*Jn=K_+^*n_-+(kf)_{\mathrm{mid}}^*Tn_M+K_-^*n_+.
```

The first term vanishes because $`n_-=0`$. Taking the additive inverse of the last term and using $`K_-=Z_X`$ gives $`(kf)_{\mathrm{mid}}^*Tn_M=Z_X^*(-n_+)`$. All sums are over finite row blocks, with empty sums equal to zero when $`\varrho=0`$. The argument applies to each column of $`n`$ independently.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L425-L429)

```lean
/-- Let the columns of n be orthogonal to both frames f and kf. Then the adjoint of the first ϱ
rows of Z(k), times minus the e_a-coordinates of n, equals the matrix of T-products of the
middle parts of kf and of n. -/
lemma xRows_conjTranspose_mul_eq {R σ} [CommRing R] [StarRing R] {𝔰 : Shape} {T : 𝔰.Form R} {k :
  T.G} {n : Matrix 𝔰.BesselIndex σ R} : (isotropicFramePair k)ᴴ * T.splitGram * n = 0 →
  zFormPair T * linkMatrix k * n = 0 → (xRows (T.frameGram k))ᴴ * -n.toRows₁ = (frameMiddle
  k.1.1)ᴴ * T * n.toRows₂.toRows₁ := by simp +contextual [← framePair_last_eq_zFormPair_mul,
  ← ext_iff, mul_apply, splitGram, frameGram, forall_fin_succ', neg_eq_iff_add_eq_zero]
```
