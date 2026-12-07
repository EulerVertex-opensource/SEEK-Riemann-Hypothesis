---
type: lemma
title: "The link equals its orthogonal complement"
status: draft
source:
  kind: note
depends_on: [grh_split_gram_mul_vec, grh_isotropic_frame_pair_mul_vec_eq_zero_iff]
uses_definitions: [grh_filling_g_2, grh_link_form, grh_rat_gram, grh_filling_2, grh_link_2, grh_link_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_link_iff_orthogonal"
  module: "New.Filling.StableCells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StableCells.lean"
  lines: "71-79"
  statement_hash: "1ce591b90f3c"
  proof_hash: "47c16e17dd0d"
---

## Statement

Let $`\mathfrak s`$ be a shape with hyperbolic multiplicity $`\rho`$ and finite index set $`\kappa`$ with a distinguished element. Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and write $`\bar a`$ for CM conjugation. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and write $`N`$ for its prime. Put $`A=\{0,\ldots,\rho-1\}`$ and $`M=\kappa\sqcup\{z\}`$, where $`A=\varnothing`$ if $`\rho=0`$. Set $`V=E^A\oplus E^M\oplus E^A`$ and let $`T=\mathrm{diag}(I_\kappa,-N)`$ on $`E^M`$, with $`N`$ viewed in $`E`$. The [Gram matrix in the split basis](../definitions/grh_rat_gram.md) $`J=J_S`$ on $`V`$ pairs the two outside blocks by identity matrices and has middle block $`T`$. Let $`\gamma\in G_S(E)`$, the [unitary group of the filling form](../definitions/grh_filling_g_2.md), the group of invertible matrices on $`V`$ satisfying $`\gamma^*J\gamma=J`$, where $`*`$ denotes conjugate transpose.

Write $`v_0`$ and $`v_-`$ for the middle and last blocks of $`v\in V`$. The [link](../definitions/grh_link_2.md) $`\mathrm{link}_T(\gamma)`$ consists of the pairs $`(v_0,(\gamma^{-1}v)_0)`$ for all $`v\in V`$ such that $`v_-=0`$ and $`(\gamma^{-1}v)_-=0`$. For every $`p\in E^{M\sqcup M}`$,

```math
p\in \mathrm{link}_T(\gamma)\quad\Longleftrightarrow\quad
\text{for every }q\in \mathrm{link}_T(\gamma),\quad q^*(T\oplus(-T))p=0.
```

## Proof

Write $`H=T\oplus(-T)`$ for the [Gram matrix of the difference of the two copies of the middle form](../definitions/grh_link_form.md) and $`\langle s,t\rangle_J=s^*Jt`$. The [kernel criterion for the isotropic frame pair](grh_isotropic_frame_pair_mul_vec_eq_zero_iff.md) identifies the kernel in the definition of the link with the vectors satisfying the two last-block conditions, and the definition of the [link matrix](../definitions/grh_link_matrix.md) identifies its image with the pairs in the statement. By [the action of the split Gram matrix on a vector](grh_split_gram_mul_vec.md), the action of $`J`$ on a block vector $`(v_+,v_0,v_-)`$ is $`(v_-,Tv_0,v_+)`$. Thus if $`s_-=t_-=0`$, then $`\langle s,t\rangle_J=s_0^*Tt_0`$.

Suppose $`p,q\in \mathrm{link}_T(\gamma)`$, represented by $`t,s\in V`$, respectively. Both $`s,t`$ and $`\gamma^{-1}s,\gamma^{-1}t`$ have zero last block. The middle-block formula gives

```math
q^*Hp=\langle s,t\rangle_J-\langle\gamma^{-1}s,\gamma^{-1}t\rangle_J=0,
```

where the last equality is the preservation of the form by the unitary group, applied to $`\gamma^{-1}`$.

Conversely, write $`p=(p_1,p_2)`$ and assume $`q^*Hp=0`$ for all $`q\in \mathrm{link}_T(\gamma)`$. Put $`X=(0,p_1,0)`$ and $`Y=(0,p_2,0)`$ in $`V`$. We seek $`x,y\in V`$ with $`x=\gamma y`$, where $`x`$ agrees with $`X`$ and $`y`$ agrees with $`Y`$ at every coordinate outside the first block. By matching matrix-vector products by changing prescribed coordinates, applied to the matrices $`I`$ and $`\gamma`$ and with both sets of free indices equal to the first block, it is enough to show $`\ell X=(\ell\gamma)Y`$ for every row vector $`\ell`$ for which both $`\ell`$ and $`\ell\gamma`$ vanish on the first block.

Fix such a row $`\ell`$. The middle Gram matrix is Hermitian and invertible, and the split Gram matrix inherits these properties. Hence the solvability of the starred row-vector equation for an invertible Hermitian matrix gives $`t\in V`$ with $`\ell=t^*J`$. Since $`\gamma`$ preserves $`J`$, we have $`J\gamma=(\gamma^{-1})^*J`$, as in the intertwining identity for the form matrix, so $`\ell\gamma=(\gamma^{-1}t)^*J`$. The first block of $`v^*J`$ is $`v_-^*`$, so the two vanishing conditions imply $`t_-=0`$ and $`(\gamma^{-1}t)_-=0`$. In particular $`q=(t_0,(\gamma^{-1}t)_0)`$ lies in $`\mathrm{link}_T(\gamma)`$. The block formula for $`J`$ now gives

```math
\ell X-(\ell\gamma)Y=t_0^*Tp_1-(\gamma^{-1}t)_0^*Tp_2=q^*Hp=0.
```

This proves the required equality for every such row. The annihilator lemma therefore supplies $`x,y`$ with the stated coordinate agreements and $`x=\gamma y`$. These agreements give $`x_-=y_-=0`$, $`x_0=p_1`$, and $`y_0=p_2`$. Since $`y=\gamma^{-1}x`$, the vector $`x`$ represents $`p`$ in the link.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/StableCells.lean#L71-L79)

```lean
/-- The link of a rational γ in the unitary group of the filling data is Lagrangian: with T =
diag(1, …, 1, −N), p lies in it iff p is orthogonal for T ⊕ (−T) to every q in the link. -/
lemma mem_link_iff_orthogonal {γ : S.G E} {p} : p ∈ link γ ↔ ∀ q ∈ link γ,
  star q ⬝ᵥ S.linkForm *ᵥ p = 0 := ⟨by
  rintro ⟨t, _, rfl⟩ _ ⟨s, _, rfl⟩; have := U.form_mulVec_mulVec γ⁻¹ s t
  simp_all [↓splitGram_mulVec, dotProduct], fun h ↦
  (exists_mulVec_eq_of_annihilator 1 γ (.range inl) (.range inl) (0 ⊕ᵥ (p ∘ inl ⊕ᵥ 0))
  (0 ⊕ᵥ (p ∘ inr ⊕ᵥ 0)) ((Surjective.forall (exists_star_vecMul_eq S.ratGram)).2 fun t a b ↦ by
  erw [vecMul_vecMul _ _ γ.1.1, U.form_mul_inv_eq γ⁻¹, ← vecMul_vecMul, ← star_mulVec] at *
  simpa [↓← dotProduct_mulVec, splitGram_mulVec, dotProduct, add_eq_zero_iff_eq_neg] using h _
    ⟨t, by aesop, rfl⟩)).imp (by aesop)⟩
```
