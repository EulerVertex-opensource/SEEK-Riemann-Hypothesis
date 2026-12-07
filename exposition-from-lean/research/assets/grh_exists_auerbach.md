---
type: lemma
title: "Auerbach's lemma for a compact family of linear forms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_auerbach"
  module: "Lib.General.LinearAlgebra.CommonEigenvectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/CommonEigenvectors.lean"
  lines: "19-33"
---

## Statement

Let $`K`$ be a field, $`U`$ a finite-dimensional $`K`$-vector space with a finite basis $`b : \iota \to U`$, $`A`$ a compact topological space, $`\ell : A \to U^*`$ a family of $`K`$-linear forms separating points of $`U`$ (i.e., if $`\ell_a(v) = 0`$ for all $`a \in A`$, then $`v = 0`$), $`L`$ a normed field, and $`\varphi : K \to L`$ a ring homomorphism such that $`a \mapsto \varphi(\ell_a(v))`$ is continuous on $`A`$ for every $`v \in U`$. Then there exist a tuple $`S : \iota \to A`$ and a basis $`z : \iota \to U`$ of $`U`$ such that:
1. the $`k`$-th coordinate functional of $`z`$ equals $`\ell_{S(k)}`$ for every $`k \in \iota`$;
2. $`\|\varphi(\ell_a(z_k))\| \le 1`$ for all $`a \in A`$ and $`k \in \iota`$.

## Proof

Because the linear forms $`\ell_a`$ ($`a \in A`$) have only $`0`$ as a common zero in the finite-dimensional space $`U`$, they span $`U^*`$. Since the determinant alternating form of the dual basis $`b^*`$ is nonzero, there exists a tuple $`a_0 : \iota \to A`$ with $`\det_{b^*}(\ell \circ a_0) \neq 0`$.

The function $`T \mapsto \|\varphi(\det_{b^*}(\ell \circ T))\|`$ on the compact space $`A^\iota`$ is continuous (since each matrix entry is $`T \mapsto \varphi(\ell_{T_j}(b_i))`$), so it attains a maximum at some tuple $`S : \iota \to A`$. Because $`\varphi`$ is injective on $`K`$ and $`\det_{b^*}(\ell \circ a_0) \neq 0`$, we have $`\|\varphi(\det_{b^*}(\ell \circ S))\| > 0`$, whence $`\det_{b^*}(\ell \circ S) \neq 0`$ and $`(\ell_{S(k)})_{k \in \iota}`$ is a basis of $`U^*`$.

Let $`z : \iota \to U`$ be the predual basis of $`U`$ corresponding to $`(\ell_{S(k)})_{k \in \iota}`$ under the canonical isomorphism $`U \cong U^{**}`$; then the $`k`$-th coordinate functional of $`z`$ is $`\ell_{S(k)}`$. For any $`a \in A`$ and $`k \in \iota`$, replacing the $`k`$-th entry of $`S`$ by $`a`$ multiplies the determinant $`\det_{b^*}(\ell \circ S)`$ by the $`k`$-th coordinate $`\ell_a(z_k)`$ (`Basis.det_smul_mk_coord_eq_det_update`). Applying $`\|\varphi(\cdot)\|`$ and using the maximality of $`S`$ gives
```math
\|\varphi(\ell_a(z_k))\| \cdot \|\varphi(\det_{b^*}(\ell \circ S))\| \le \|\varphi(\det_{b^*}(\ell \circ S))\|,
```
and dividing by the positive number $`\|\varphi(\det_{b^*}(\ell \circ S))\|`$ yields $`\|\varphi(\ell_a(z_k))\| \le 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/CommonEigenvectors.lean#L19-L33)

```lean
lemma exists_auerbach {K U A L ι} [Field K] [AddCommGroup U] [Module K U] [Module.Finite K U]
    [Fintype ι] {_ : TopologicalSpace A} [CompactSpace A] [NormedField L] (b : Basis ι K U) (ℓ : A →
    Dual K U) (h : ∀ v, (∀ a, ℓ a v = 0) → v = 0) (φ : K →+* L) (hc : ∀ v, Continuous fun a ↦ φ
    (ℓ a v)) : ∃ᵉ (S : ι → A) (z), (∀ k, coord z k = ℓ (S k)) ∧ ∀ a k, ‖φ (ℓ a (z k))‖ ≤ 1 := by
  choose a p using not_forall.1 (AlternatingMap.coe_multilinearMap_injective.ne
    b.dualBasis.det_ne_zero ∘ MultilinearMap.ext_of_span_eq_top fun _ ↦
    span_eq_top_of_ne_zero (by simpa using mt <| h ·))
  choose S hS using (funext (φ.map_det <| b.dualBasis.toMatrix <| ℓ ∘ ·) ▸ (continuous_matrix (by
    simp [Basis.toMatrix, (hc _).comp', continuous_apply])).matrix_det).norm.exists_forall_ge' a
    (by simp)
  have p := (norm_pos_iff.2 (by simpa)).trans_le (hS a)
  have q := b.dualBasis.is_basis_iff_det.2 (by simpa using! p)
  use S, (dualBasis (.mk q.1 q.2.ge)).map (evalEquiv ..).symm, by bound
  simpa [p, Basis.det] using fun a k ↦ congr(‖φ ($(det_smul_mk_coord_eq_det_update ..) _)‖).trans_le
    (Function.comp_update ℓ S .. ▸ hS _ :)
```
