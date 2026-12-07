---
type: lemma
title: "Lower bound for the first minimum of the Hom lattice"
status: draft
source:
  kind: note
depends_on: [grh_exists_short_basis, grh_mem_and_norm_le_of_vec_at_point, grh_first_minimum_pos]
uses_definitions: [grh_first_minimum, grh_short_basis_const, grh_cm_type_2, grh_space_2, grh_space_hom, grh_base_lattice, grh_vec_to_mat, grh_arch_coords, grh_vec_at_point]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "firstMinimum_mul_le_hom"
  module: "New.Rows.SparseThetaSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/SparseThetaSum.lean"
  lines: "99-112"
---

## Statement

Let $`E`$ have a [CM type](../definitions/grh_cm_type_2.md), so $`E`$ is a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be nonempty finite index sets and let $`s:n\to\{1,-1\}`$ and $`s':n'\to\{1,-1\}`$ be sign functions. Take [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) $`S`$ and $`T`$ over $`E`$ of signatures $`s`$ and $`s'`$, respectively. The chosen points determine their [base lattices](../definitions/grh_base_lattice.md) and the Euclidean norms of their [archimedean coordinates](../definitions/grh_arch_coords.md). Write $`\lambda_V`$ for the [first minimum capped at one](../definitions/grh_first_minimum.md) of the base lattice of $`V`$, using the chosen point of $`V`$, for $`V=S,T`$ and the [Hermitian Hom space](../definitions/grh_space_hom.md) $`\mathrm{Hom}(S,T)`$.

Let $`N`$ be a nonzero natural number whose image in $`\mathcal O_E`$ lies in the different ideal $`\mathfrak D_{E/\mathbb Q}`$. Then
```math
\frac{\lambda_S \cdot \lambda_T}{\mathrm{shortBasisConst}(E, n, N)\,|n'|\,|n|} \le \lambda_{\mathrm{Hom}(S,T)},
```
where $`\mathrm{shortBasisConst}(E,n,N)`$ is the [short-basis constant](../definitions/grh_short_basis_const.md).

## Proof

Since $`\lambda_S,\lambda_T\le 1`$ and the denominator is a positive integer, the left-hand side is at most $`1`$. By the definition of the capped first minimum, it suffices to bound $`\|z\|`$ below by the left-hand side for every nonzero $`z`$ in the base lattice of $`\mathrm{Hom}(S,T)`$. Here $`\|z\|`$ is the Euclidean norm of the Hom archimedean coordinates of $`z`$.

By the [existence of a short basis](../assets/grh_exists_short_basis.md) for $`S`$, take an invertible matrix $`Y`$ over $`E`$ whose columns lie in the base lattice of $`S`$ and have archimedean norm at most $`\mathrm{shortBasisConst}(E,n,N)\,\lambda_S^{-1}`$. Write $`Z=\mathrm{vecToMat}(z)`$ using the [matrix reshaping map](../definitions/grh_vec_to_mat.md). Since $`z\ne 0`$ and $`Y`$ is invertible, $`ZY\ne 0`$. Choose a column $`y`$ of $`Y`$ for which $`Zy\ne 0`$.

Write $`x_S,x_T`$ for the chosen adelic points and $`\iota`$ for the diagonal embedding into the adeles. Reshaping the [adelic coordinates](../definitions/grh_vec_at_point.md) of $`z`$ at the Hom point gives the matrix $`K=x_T^{-1}\iota(Z)x_S`$. Thus the coordinates of $`Zy`$ at the point of $`T`$ are $`K`$ times the coordinates of $`y`$ at the point of $`S`$. The finite entries of $`K`$ are integral because $`z`$ belongs to the Hom base lattice. At each infinite place $`w`$, the Euclidean operator norm of $`K_w`$ is at most $`|n'|\,|n|`$ times its largest entry in absolute value, and that entry bound is at most $`\|z\|`$.

Apply the [lattice membership and norm estimate from adelic coordinates](../assets/grh_mem_and_norm_le_of_vec_at_point.md) with matrix $`K`$ and scalar $`1`$. The finite integrality and the membership of $`y`$ in the base lattice of $`S`$ show that $`Zy`$ belongs to the base lattice of $`T`$. Since $`Zy\ne 0`$, its archimedean norm is at least $`\lambda_T`$. The same estimate bounds that norm above by $`|n'|\,|n|\,\|z\|\,\mathrm{shortBasisConst}(E,n,N)\,\lambda_S^{-1}`$. Using [positivity](../assets/grh_first_minimum_pos.md) of $`\lambda_S`$ and rearranging gives the required lower bound on $`\|z\|`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/SparseThetaSum.lean#L99-L112)

```lean
lemma firstMinimum_mul_le_hom {N} [NeZero N] (hd : ↑N ∈ differentIdeal ℤ (𝓞 E)) :
    S.firstMinimum * T.firstMinimum / (shortBasisConst E n N * Fintype.card n' * Fintype.card n) ≤
  (S.hom T).firstMinimum := by
  rw [le_firstMinimum_iff]
  use by grw [firstMinimum_le_one, firstMinimum_le_one] <;> simp [Nat.cast_inv_le_one,
    ← Nat.cast_mul], fun z _ o ↦ ?_
  choose Y hY hY' using S.exists_short_basis hd
  choose a b using (T.mem_and_norm_le_of_vecAtPoint _ S · (vecToMat (vecAtPoint _ z)) 1 (fun w ↦
    l2_opNorm_le_of_apply ((archCoords _ z).norm_apply_le ⟨w, ·, ·⟩)) (by erw [one_smul,
    vecAtPoint_hom _ _ (vecToMat z), ratMap_mulVec_vecAtPoint]))
  have := S.firstMinimum_pos
  grw [firstMinimum_le (a _ (by simp_all [baseLattice]) (hY _)) (Function.ne_iff.1 fun H :
    (vecToMat z * Y.1)ᵀ = 0 ↦
    o (by simpa using! congr(matToVec ($Hᵀ * Y.2)))).choose_spec, b, hY']; simp [field]
```
