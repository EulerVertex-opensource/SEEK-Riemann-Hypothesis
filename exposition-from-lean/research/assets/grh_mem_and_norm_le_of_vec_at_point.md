---
type: lemma
title: "Lattice membership and a norm bound from adelic coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_2, grh_vec_at_point, grh_base_lattice, grh_arch_coords, grh_cm_type_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.mem_and_norm_le_of_vecAtPoint"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "42-48"
  statement_hash: "776b5558a23f"
  proof_hash: "fc4f3b2eb341"
---

## Statement

Let $`E`$ be a CM number field with a [CM type structure](../definitions/grh_cm_type_2.md), a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Let $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ be its adele ring and finite adele ring, respectively, and let $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ be the subring of finite adeles integral at every finite place.

Let $`n`$ and $`m`$ be finite index sets, possibly empty, and let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$. Fix a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) $`V=(J_V,x_V)`$ of type $`s`$. Its data satisfy $`J_V\in M_{n\times n}(E)`$, $`x_V\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x_V^*J_Vx_V`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at every finite place, with $`J_V`$ embedded entrywise. Given $`\xi\in E^n`$, let $`W=(J_W,x_W)`$ be an adelic Hermitian space with a point of type $`t`$ on $`m`$, with the corresponding Gram identity, and let $`\eta\in E^m`$.

For $`U=V`$ or $`W`$, write $`x_U^{-1}y=x_U^{-1}\iota(y)`$ for the [adelic coordinates](../definitions/grh_vec_at_point.md), where $`\iota`$ is the diagonal adelic embedding applied coordinatewise and has archimedean components $`\Phi_w`$. Write $`(x_U^{-1}y)_f`$ for the finite component and $`(x_U^{-1}y)_w`$ for the component at the infinite place $`w`$. The [base lattice](../definitions/grh_base_lattice.md) $`L_U`$ consists of the vectors $`y`$ for which every entry of $`(x_U^{-1}y)_f`$ belongs to $`\widehat{\mathcal O}_E`$. Let $`(x_U^{-1}y)_\infty`$ be the vector of [archimedean coordinates](../definitions/grh_arch_coords.md), all entries of $`(x_U^{-1}y)_w`$ indexed by the infinite places and the coordinate index set of $`U`$, equipped with the Euclidean norm.

Let $`k\in M_{n\times m}(\mathbb A_E)`$, $`N\in\mathbb N`$, and $`c\in\mathbb R`$. Write $`k_w`$ and $`k_f`$ for the entrywise components at $`w`$ and in the finite adeles. Assume that $`\|k_w\|_{2\to2}\le c`$ at every infinite place $`w`$ and that

```math
x_V^{-1}\xi=N\bigl(k\,x_W^{-1}\eta\bigr).
```

Then both of the following hold. If every entry of $`Nk_f`$ belongs to $`\widehat{\mathcal O}_E`$ and $`\eta\in L_W`$, then $`\xi\in L_V`$. In all cases,

```math
\|(x_V^{-1}\xi)_\infty\|_2\le N c\,\|(x_W^{-1}\eta)_\infty\|_2.
```

## Proof

Taking finite components gives $`(x_V^{-1}\xi)_f=(Nk_f)(x_W^{-1}\eta)_f`$, which is integral when the entries of $`Nk_f`$ and of $`(x_W^{-1}\eta)_f`$ are, so $`\xi\in L_V`$. At each infinite place $`(x_V^{-1}\xi)_w=Nk_w(x_W^{-1}\eta)_w`$, so $`\|(x_V^{-1}\xi)_w\|_2\le Nc\|(x_W^{-1}\eta)_w\|_2`$ by the operator-norm inequality (here $`c\ge0`$, as $`E`$ has an infinite place), and summing squares over the infinite places gives the bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L42-L48)

```lean
/-- Suppose the adelic coordinates of ξ for V are N·k times those of η for W, with k of operator
norm ≤ c at each infinite place. Then ‖ξ‖ ≤ Nc‖η‖; ξ is in V's lattice if η is in W's and N·k_f is
integral. -/
lemma mem_and_norm_le_of_vecAtPoint ξ {t} (W : Space E m t) η k (N : ℕ) {c} (h' :
  ∀ w, ‖k.map (·.1 w)‖ ≤ c) (e : V.vecAtPoint ξ = N • k *ᵥ W.vecAtPoint η) :
  ((∀ i j, N * (k i j).2 ∈ Ô E) → η ∈ W.baseLattice → ξ ∈ V.baseLattice) ∧ ‖V.archCoords ξ‖ ≤
  N * c * ‖W.archCoords η‖ := ⟨by simp_all [mulVec, mul_sum, ← mul_assoc, mul_mem], le_of_sq_le_sq
  (by simp [e, mul_pow, norm_sq_eq, Fintype.sum_prod_type]; rw [mul_sum]; gcongr
      grw [← norm_sq_eq (.toLp 2 _), mul_assoc, ← mul_pow, ← h' ‹_›, ← l2_opNorm_mulVec]
      simp [mulVec, norm_sq_eq, mul_sum]) (by grw [← h' ofNonempty]; bound)⟩
```
