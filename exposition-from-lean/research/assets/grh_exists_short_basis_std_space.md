---
type: lemma
title: "A short basis for the standard space with a finite adelic translate"
status: draft
source:
  kind: note
depends_on: [grh_one_le_first_minimum, grh_space_norm_apply_le, grh_move_vec_at_point, grh_exists_short_basis]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_short_basis_const, grh_std_space_2, grh_base_lattice, grh_arch_coords, grh_space_move, grh_vec_at_point, grh_first_minimum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_short_basis_stdSpace"
  module: "Lib.Adelic.Transference.MassBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Transference/MassBasic.lean"
  lines: "101-107"
  statement_hash: "4ad54acbd052"
  proof_hash: "dd40e64e9169"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`n`$ be a finite index set, and let $`f`$ be the number of infinite places of $`E`$. Let $`N\in\mathbb N`$ satisfy $`N\ne 0`$ and suppose its image in $`\mathcal O_E`$ belongs to the different ideal $`\mathfrak D_{E/\mathbb Q}`$. Write $`\mathbb A_{E,f}`$ for the finite adeles of $`E`$, $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place, and $`\iota:E\to\mathbb A_{E,f}`$ for the diagonal map. For every $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$ satisfying $`g^*g=1`$, with $`*`$ denoting conjugate transpose for the involution induced by CM conjugation, there exists $`Y\in\mathrm{GL}_n(E)`$ such that every entry of $`g^{-1}\iota(Y)`$ lies in $`\widehat{\mathcal O}_E`$, where $`\iota`$ is applied entrywise, and for every complex embedding $`\varphi:E\hookrightarrow\mathbb C`$ and every $`i,j\in n`$, one has
```math
|\varphi(Y_{ij})|\le 6N(f|n|)^2.
```

## Proof

Put $`C=6N(f|n|)^2`$ and let $`V=I_n\cdot(1,g)`$ be the [translate](../definitions/grh_space_move.md) of the [standard space](../definitions/grh_std_space_2.md) $`I_n`$ by $`(1,g)`$. The standard space has identity adelic point and all signs equal to $`+1`$. By the definition of the translate, the adelic point $`x_V`$ has identity component at every infinite place and finite component $`g`$. Thus the [adelic coordinates](../definitions/grh_vec_at_point.md) $`x_V^{-1}y`$ of $`y\in E^n`$ have finite component $`g^{-1}\iota(y)`$ and component $`(\Phi_w(y_i))_{i\in n}`$ at each infinite place $`w`$. By the definition of the [base lattice](../definitions/grh_base_lattice.md), $`y\in L_V`$ means that every coordinate of $`g^{-1}\iota(y)`$ belongs to $`\widehat{\mathcal O}_E`$. By the definition of the [archimedean coordinates](../definitions/grh_arch_coords.md), the Euclidean coordinate of $`(x_V^{-1}y)_\infty`$ indexed by $`(w,i)`$ is $`\Phi_w(y_i)`$.

Let $`\lambda_V`$ be the [first minimum](../definitions/grh_first_minimum.md) of $`L_V`$ capped at one. The signs of $`V`$ are constant, so the [lower bound for the first minimum when all signs agree](grh_one_le_first_minimum.md) gives $`1\le\lambda_V`$. The definition of $`\lambda_V`$ takes the infimum of the set consisting of $`1`$ and the Euclidean norms of all nonzero lattice vectors. This set is bounded below by $`0`$ and contains $`1`$, so $`\lambda_V\le 1`$. Hence $`\lambda_V=1`$.

Apply the [existence of a short basis in an adelic lattice](grh_exists_short_basis.md) to $`V`$ and $`N`$, using the given different-ideal membership. It yields $`Y\in\mathrm{GL}_n(E)`$ such that every column $`y_j=(Y_{ij})_{i\in n}`$ belongs to $`L_V`$ and has $`\|(x_V^{-1}y_j)_\infty\|_2\le C/\lambda_V=C`$. Because $`\iota(Y)`$ has columns $`\iota(y_j)`$, the $`j`$th column of $`g^{-1}\iota(Y)`$ is $`g^{-1}\iota(y_j)`$. The lattice membership of every $`y_j`$ therefore gives the required entrywise integrality.

Fix a complex embedding $`\varphi`$ and indices $`i,j\in n`$. Let $`w`$ be the infinite place induced by $`\varphi`$. The chosen embedding $`\Phi_w`$ induces the same place, so $`|\varphi(a)|`$ and $`|\Phi_w(a)|`$ both equal the value of $`w`$ at each $`a\in E`$. The modulus of the $`(w,i)`$ coordinate is at most the Euclidean norm. Consequently
```math
|\varphi(Y_{ij})|=|\Phi_w(Y_{ij})|\le\|(x_V^{-1}y_j)_\infty\|_2\le C,
```
as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Transference/MassBasic.lean#L101-L107)

```lean
/-- Let N ≠ 0 be a natural number in the different of E, g in G_f. Some Y in GL_n(E) has columns in
the lattice L_g of I_n (g⁻¹Y is integral) and entries of absolute value ≤ 6N(fn)² at every complex
embedding, f the number of infinite places. -/
lemma exists_short_basis_stdSpace {N : ℕ} [NeZero N] (h : ↑N ∈ differentIdeal ℤ (𝓞 E)) (g :
  Gf E n) : ∃ Y : GL n E, IsIntMatrix (Ô E) (↑↑g⁻¹ * Y.1.map (↑)) ∧
  ∀ (φ : _ →+* ℂ) i j, ‖φ (Y i j)‖ ≤ shortBasisConst E n N := by
  choose Y a H using ((stdSpace ..).move (1, g)).exists_short_basis h
  use Y, ?_, fun φ i ↦ ?_ <;> try grw [← one_le_firstMinimum, ← norm_apply_le _ (.mk φ, i)] at H
  all_goals simp_all [IsIntMatrix, baseLattice, archCoords, ↓move_vecAtPoint, entrywise,
    ← InfinitePlace.apply]
```
