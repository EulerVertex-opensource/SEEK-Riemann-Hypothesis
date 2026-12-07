---
type: lemma
title: "Symmetry of the split lattice Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lat_middle, grh_lat_middle_gram, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.transpose_splitGram"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "114-115"
  statement_hash: "f6b1e785437e"
  proof_hash: "7d2b27ecf740"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$, and let $`F`$ be any commutative ring.

Put $`\mu=\kappa\sqcup\{z\}`$ and let $`T=T^{\mathrm{lat}}_{S,F}=T^{\mathrm{lat}}_{\mathfrak s}(N_F)`$ be the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) over $`F`$, the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md) at $`N_F`$, where $`N_F`$ is the image of the natural number $`N`$ of $`S`$ in $`F`$. In the order $`\kappa,\{z\}`$, the blocks of $`T`$ are the matrix $`\mathrm{diag}_{k_0}(0)`$, the diagonal scaling by $`0`$ at $`k_0`$, the column $`c`$ with $`c_{k_0}=-1`$ and $`c_i=0`$ for $`i\ne k_0`$, its transpose $`c^{\mathsf T}`$, and the one-entry block $`(-N_F)`$, respectively. On the index set $`\{0,\dots,\varrho-1\}\sqcup\mu\sqcup\{0,\dots,\varrho-1\}`$, the [split Gram matrix](../definitions/grh_split_gram.md)

```math
J_T=\begin{pmatrix}0&0&I_\varrho\\0&T&0\\I_\varrho&0&0\end{pmatrix}
```

is symmetric, so $`J_T^{\mathsf T}=J_T`$.

## Proof

Equip $`F`$ with the identity involution $`a^*=a`$. It preserves addition and is involutive. It reverses multiplication because $`F`$ is commutative, so it makes $`F`$ a ring with involution.

With this involution, $`T`$ is a Hermitian invertible matrix, and hence so is the split Gram matrix $`J_T`$ built from it. In particular $`J_T^{\mathsf H}=J_T`$.

For all row and column indices $`i,j`$, one has $`(J_T^{\mathsf H})_{ij}=((J_T)_{ji})^*=(J_T)_{ji}=(J_T^{\mathsf T})_{ij}`$. Thus $`J_T^{\mathsf T}=J_T^{\mathsf H}=J_T`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L114-L115)

```lean
lemma transpose_splitGram : (S.latMiddle F).splitGramᵀ = (S.latMiddle F).splitGram :=
  .trans (by rfl) conjTranspose_eq
```
