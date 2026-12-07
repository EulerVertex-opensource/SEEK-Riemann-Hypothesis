---
type: lemma
title: "Gram pairing of link matrices under isotropic frame orthogonality"
status: draft
source:
  kind: note
depends_on: [grh_isotropic_frame_pair_mul_vec_eq_zero_iff, grh_split_gram_mul_vec]
uses_definitions: [grh_bessel_index, grh_isotropic_frame_pair, grh_rat_gram, grh_link_matrix, grh_rat_middle, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.gram_linkMatrix_mul"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "125-134"
  statement_hash: "3afa4599f0ae"
  proof_hash: "d2423fe9681a"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and use its CM involution to form the conjugate transpose $`(-)^{\mathrm H}`$. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), with $`\rho`$ hyperbolic pairs, finite index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. Put $`F=\{0,\ldots,\rho-1\}`$, $`M=\kappa\sqcup\{z\}`$, and $`B=F\sqcup(M\sqcup F)`$, where $`z`$ denotes the singleton index. Write $`T=T_{S,E}=\mathrm{diag}(I_\kappa,-N)`$ for the [standard middle Gram matrix](../definitions/grh_rat_middle.md), with the prime $`N`$ of $`S`$ viewed in $`E`$. In the three blocks of $`B`$, the [Gram matrix](../definitions/grh_rat_gram.md) over $`E`$ in the split basis $`J=J_S`$ and the group $`G=G_S(E)`$ are given by

```math
J=\begin{pmatrix}0&0&I_F\\0&T&0\\I_F&0&0\end{pmatrix},
\qquad G=\{g\in\mathrm{GL}_B(E):g^{\mathrm H}Jg=J\}.
```

For $`g\in G`$, let $`P_g=(f_X\mid gf_X)`$ be the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md), the $`B\times(F\sqcup F)`$ matrix with columns $`e_r`$ in the first block and $`ge_r`$ in the second, where $`e_r`$ is the coordinate vector for $`r`$ in the first copy of $`F`$ in $`B`$. Let $`L_g`$ be the [link matrix](../definitions/grh_link_matrix.md), the matrix of $`x\mapsto(x_M,(g^{-1}x)_M)`$, where the subscript $`M`$ denotes restriction to the middle coordinates. Group elements in matrix expressions denote their underlying matrices.

Let $`\sigma`$ and $`\tau`$ be arbitrary index sets, let $`\gamma,\gamma'\in G`$, and let $`t`$ and $`t'`$ be matrices over $`E`$ with row index $`B`$ and column indices $`\sigma`$ and $`\tau`$, respectively. Assume $`P_\gamma^{\mathrm H}Jt=0`$ and $`P_{\gamma'}^{\mathrm H}Jt'=0`$. Then for every $`a,c\in E`$,

```math
(L_\gamma t)^{\mathrm H}
\begin{pmatrix}aT&0\\0&-cT\end{pmatrix}
(L_{\gamma'}t')
=a(t^{\mathrm H}Jt')-c\bigl(t^{\mathrm H}J((\gamma\gamma'^{-1})t')\bigr).
```

## Proof

Fix $`a,c\in E`$ and an entry $`(i,j)\in\sigma\times\tau`$. Write $`x=t_{\bullet i}`$ and $`y=t'_{\bullet j}`$. Taking the $`i`$-th and $`j`$-th columns of the two hypotheses gives $`P_\gamma^{\mathrm H}Jx=0`$ and $`P_{\gamma'}^{\mathrm H}Jy=0`$. Each equation says that the column vector lies in the kernel of the indicated matrix acting on vectors. By [the kernel criterion for the isotropic frame pair](grh_isotropic_frame_pair_mul_vec_eq_zero_iff.md), the last $`F`$-coordinates of both $`x`$ and $`\gamma^{-1}x`$ vanish, and the last $`F`$-coordinates of both $`y`$ and $`\gamma'^{-1}y`$ vanish.

For vectors $`u`$ and $`v`$ with zero last $`F`$-coordinates, [the block formula for the action of the split Gram matrix](grh_split_gram_mul_vec.md) gives $`Jv=(0,Tv_M,v_F)`$, where $`v_F`$ denotes the first $`F`$-coordinates. The first block contributes zero to $`u^{\mathrm H}Jv`$ because the corresponding block of $`Jv`$ is zero. The last block contributes zero because the corresponding block of $`u`$ is zero. Thus $`u^{\mathrm H}Jv=u_M^{\mathrm H}Tv_M`$. This applies to both $`(x,y)`$ and $`(\gamma^{-1}x,\gamma'^{-1}y)`$.

By the definition of the link matrix, the selected columns of $`L_\gamma t`$ and $`L_{\gamma'}t'`$ are the stacked vectors $`(x_M,(\gamma^{-1}x)_M)`$ and $`(y_M,(\gamma'^{-1}y)_M)`$. Multiplying against the displayed block diagonal matrix, the $`(i,j)`$ entry on the left is

```math
a x_M^{\mathrm H}Ty_M-c(\gamma^{-1}x)_M^{\mathrm H}T(\gamma'^{-1}y)_M
=a x^{\mathrm H}Jy-c(\gamma^{-1}x)^{\mathrm H}J(\gamma'^{-1}y).
```

Since $`\gamma^{-1}\in G`$, it preserves the pairing $`(u,v)\mapsto u^{\mathrm H}Jv`$ by the preservation of the sesquilinear form by the unitary group. Apply this with $`u=x`$ and $`v=(\gamma\gamma'^{-1})y`$. The group law gives $`\gamma^{-1}v=\gamma'^{-1}y`$, so

```math
(\gamma^{-1}x)^{\mathrm H}J(\gamma'^{-1}y)
=x^{\mathrm H}J((\gamma\gamma'^{-1})y).
```

Substitution yields the $`(i,j)`$ entry on the right. Entrywise equality proves the matrix identity, with all sums taken over the finite row and block index sets.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L125-L134)

```lean
lemma gram_linkMatrix_mul {t : Matrix 𝔰.BesselIndex σ E} {t' : Matrix 𝔰.BesselIndex τ E} (h :
  (isotropicFramePair γ)ᴴ * S.ratGram * t = 0) (h' : (isotropicFramePair γ')ᴴ * S.ratGram * t' = 0)
  (a c : E) : (linkMatrix γ * t)ᴴ * (a • S.ratMiddle E).fromBlocks 0 0 (-c • S.ratMiddle E) *
  (linkMatrix γ' * t') =
  a • (tᴴ * S.ratGram * t') - c • (tᴴ * S.ratGram * ((γ * γ'⁻¹).1.1 * t')) := by
  ext i j; obtain ⟨⟩ := isotropicFramePair_mulVec_eq_zero_iff.1 congr($hᵀ i),
    isotropicFramePair_mulVec_eq_zero_iff.1 congr($h'ᵀ j)
  show star (_ *ᵥ _) ᵥ* _ ⬝ᵥ _ *ᵥ _ = a * _ ᵥ* _ ⬝ᵥ _ - c * star (t · i) ᵥ* _ ⬝ᵥ _ *ᵥ _
  simp_all [↓← dotProduct_mulVec, ↓← U.form_mulVec_mulVec γ⁻¹ (t · i), ↓splitGram_mulVec,
    fromBlocks_mulVec, neg_mulVec, dotProduct, mul_add, Finset.mul_sum]; grind
```
