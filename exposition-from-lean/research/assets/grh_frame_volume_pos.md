---
type: lemma
title: "Strict positivity of the frame volume"
status: draft
source:
  kind: note
depends_on: [grh_bessel_frame_injective, grh_j1_eq]
uses_definitions: [grh_frame_volume, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameVolume_pos"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "138-144"
  statement_hash: "263077e345fb"
  proof_hash: "140f8447b93a"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Use the complex coordinate space with basis $`(e_i)_{i\in[\varrho]}`$, $`(x_a)_{a\in\kappa}`$, $`z`$, and $`(e_i^*)_{i\in[\varrho]}`$, where $`[\varrho]=\{0,\ldots,\varrho-1\}`$. Let $`J_1`$ be the Hermitian Gram matrix that pairs $`e_i`$ with $`e_i^*`$ by identity blocks, is the identity on the $`x_a`$ block, and acts as $`-1`$ on $`z`$, with all other pairings zero. Let $`F`$ be the matrix with columns $`(e_0,\ldots,e_{\varrho-1},z)`$, and let $`\dagger`$ denote conjugate transpose. For every $`\gamma\in G_1(\mathfrak s)=\{g\in\mathrm{GL}(\mathbb C^{2\varrho+|\kappa|+1}):g^\dagger J_1g=J_1\}`$, the real [frame volume](../definitions/grh_frame_volume.md) satisfies

```math
\Delta_{\mathrm{fr}}(\gamma)=\left|\det\!\left(((I-J_1)F)^\dagger\gamma^{-1}F\right)\right|>0.
```

## Proof

Set $`A=((I-J_1)F)^\dagger\gamma^{-1}F`$. If the square matrix $`A`$ had zero determinant, it would have a nonzero kernel vector $`u\in\mathbb C^{[\varrho+1]}`$. Put $`w=\gamma^{-1}Fu`$. The equation $`Au=0`$ gives $`((I-J_1)F)^\dagger w=0`$.

The columns of $`(I-J_1)F`$ are $`e_i-e_i^*`$ for $`i\in[\varrho]`$ and $`2z`$ in the last position, by the [column decomposition of the split Gram matrix](grh_j1_eq.md). Hence the kernel equation gives $`w_{e_i}=w_{e_i^*}`$ for every $`i`$ and $`w_z=0`$. Evaluating the Hermitian form with these coordinate identities yields

```math
 w^\dagger J_1w
 =\sum_{i\in[\varrho]}\bigl(\overline{w_{e_i}}w_{e_i^*}+\overline{w_{e_i^*}}w_{e_i}\bigr)+\sum_{a\in\kappa}|w_{x_a}|^2-|w_z|^2
 =2\sum_{i\in[\varrho]}|w_{e_i}|^2+\sum_{a\in\kappa}|w_{x_a}|^2\ge 0.
```

On the other hand, $`\gamma^{-1}`$ belongs to the same unitary group, so it preserves the $`J_1`$ form. The vector $`Fu`$ has coordinates only in the first block and at $`z`$. The first block is totally isotropic and orthogonal to $`z`$, so, writing $`u_z`$ for the last coordinate of $`u`$, we have

```math
 w^\dagger J_1w=(Fu)^\dagger J_1(Fu)=-|u_z|^2\le 0.
```

Thus the sum of nonnegative terms in the first display vanishes. Each $`w_{e_i}`$ and $`w_{x_a}`$ is zero, and the kernel equations then give $`w_{e_i^*}=0`$ and $`w_z=0`$. This yields $`Fu=\gamma w=0`$. The columns of $`F`$ are distinct standard basis vectors, by [injectivity of the Bessel frame index map](grh_bessel_frame_injective.md), so $`F^\dagger F=I`$ because the Gram matrix of an injective inclusion matrix is the identity. Multiplying $`Fu=0`$ by $`F^\dagger`$ gives $`u=0`$, a contradiction. Therefore $`\det A\ne 0`$, and its complex absolute value is strictly positive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/VolumeKernel.lean#L138-L144)

```lean
/-- The volume weight Δ(y) is strictly positive for every y ∈ G₁. -/
lemma frameVolume_pos : 0 < frameVolume γ := by
  simp_rw [frameVolume, norm_pos_iff, ← exists_mulVec_eq_zero_iff.not, ← mulVec_mulVec]; rintro ⟨⟩
  set w := γ⁻¹.1.1 *ᵥ _ with ← e
  simpa [inclMatrix_gram_eq_one besselFrame_injective, *] using congr(𝔰.frameColsᴴ *ᵥ γ *ᵥ $(e.trans
    (dotProduct_star_self_pos_iff.not_left.1 (have := e ▸ U.form_mulVec_mulVec ..
    by simp_all [-sub_mulVec, inclMatrix, entrywise, sum_univ_castSucc, funext_iff,
      forall_fin_succ', add_neg_eq_zero, J₁_eq, RCLike.conj_mul, not_lt_of_ge]))))
```
