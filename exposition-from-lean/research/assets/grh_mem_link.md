---
type: lemma
title: "A block-coordinate criterion for membership in the link"
status: draft
source:
  kind: note
depends_on: [grh_isotropic_frame_pair_mul_vec_eq_zero_iff]
uses_definitions: [grh_link_2, grh_isotropic_frame_pair, grh_link_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_link"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "28-32"
  statement_hash: "7957b79c0bf3"
  proof_hash: "791bff602066"
---

## Statement

Let $`F`$ be a commutative ring with involution, and let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Set $`I=\{0,\ldots,\rho-1\}`$, $`M=\kappa\sqcup\{\ast\}`$, and $`B=I\sqcup(M\sqcup I)`$, with $`I=\varnothing`$ when $`\rho=0`$. Write each vector in $`F^B`$ in first, middle, and last blocks, and let $`\mathrm{mid}`$ and $`\mathrm{last}`$ denote the middle and last projections.

Let $`T`$ be any $`M\times M`$ matrix over $`F`$, and let $`J`$ be the $`B\times B`$ block matrix with $`T`$ in the middle diagonal block, identity blocks in positions $`(1,3)`$ and $`(3,1)`$, and zero elsewhere. Let $`J=J_T`$ and $`\gamma\in U(J_T)`$, the subgroup of $`\mathrm{GL}_B(F)`$ consisting of matrices $`A`$ satisfying $`A^*JA=J`$, where $`A^*`$ denotes conjugate transpose. Write $`A`$ for the matrix of $`\gamma`$. Let $`E=(f_X\mid\gamma f_X)`$ be the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md), the matrix with columns indexed by $`I\sqcup I`$, given on the first copy by the first-block coordinate vectors $`e_i`$ and on the second copy by $`Ae_i`$. The [link](../definitions/grh_link_2.md) $`\mathrm{link}_T(\gamma)`$ is the image of $`\ker(E^*J)`$ under $`t\mapsto(\mathrm{mid}(t),\mathrm{mid}(A^{-1}t))`$, viewed as a submodule of $`F^{M\sqcup M}`$.

For every $`p\in F^{M\sqcup M}`$, let $`p_L`$ and $`p_R`$ be its restrictions to the first and second copies of $`M`$. Then $`p\in\mathrm{link}_T(\gamma)`$ if and only if there exists $`a\in F^I`$ such that the middle and last blocks of $`A(a,p_R,0)`$ are $`(p_L,0)`$, where each displayed zero is the zero vector in the last copy of $`F^I`$.

## Proof

By the definition of the link as the image of a kernel, $`p`$ belongs to the link exactly when there is a vector $`t\in F^B`$ in that kernel whose image under the [link matrix](../definitions/grh_link_matrix.md) $`L_\gamma`$ is $`p`$. The [kernel criterion for the isotropic frame pair](grh_isotropic_frame_pair_mul_vec_eq_zero_iff.md) says that kernel membership is equivalent to $`\mathrm{last}(t)=0`$ and $`\mathrm{last}(A^{-1}t)=0`$, since the indices $`e_a^*`$ range over the last block. By the definition of $`L_\gamma`$, the two components of the image are $`\mathrm{mid}(t)`$ and $`\mathrm{mid}(A^{-1}t)`$, in that order. Equality of functions on $`M\sqcup M`$ is equivalent to equality on both copies of $`M`$, so the image condition is exactly $`\mathrm{mid}(t)=p_L`$ and $`\mathrm{mid}(A^{-1}t)=p_R`$.

Suppose first that $`p`$ belongs to the link and choose such a $`t`$. Put $`v=A^{-1}t`$. Its middle block is $`p_R`$ and its last block is zero, so $`v=(a,p_R,0)`$, where $`a`$ is its first block. Since $`A`$ is invertible, $`Av=t`$. The middle and last blocks of $`t`$ are $`(p_L,0)`$, so $`a`$ satisfies the required condition.

Conversely, given a witness $`a`$, put $`v=(a,p_R,0)`$ and $`t=Av`$. Then $`A^{-1}t=v`$. By the assumed block equality for $`t`$ and the construction of $`v`$, both last blocks vanish and the two middle blocks are $`p_L`$ and $`p_R`$, respectively. The kernel criterion therefore places $`t`$ in $`\ker(E^*J)`$, and the link-matrix formula sends it to $`p`$. Thus $`p`$ belongs to the link. The block decompositions also apply when $`I`$ is empty, in which case $`F^I`$ consists of the unique empty vector.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L28-L32)

```lean
lemma mem_link {p} : p ∈ link γ ↔ ∃ a, (γ.1.1 *ᵥ (a ⊕ᵥ (p ∘ inr ⊕ᵥ 0))) ∘ inr = p ∘ inl ⊕ᵥ 0 :=
  (mulVec_surjective_of_invertible γ).exists.trans (by
    simp [funext_iff, @exists_sum (Fin _), @exists_sum 𝔰.MiddleIndex,
      @Sum.forall 𝔰.MiddleIndex, -Sum.forall]
    simp [← funext_iff]; tauto)
```
