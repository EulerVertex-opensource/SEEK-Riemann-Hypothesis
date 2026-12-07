---
type: lemma
title: "Span of paired determinant products for a real Weil translate of variable minors"
status: draft
source:
  kind: note
depends_on: [grh_real_pair_weil_poly_vector]
uses_definitions: [grh_real_pair_weil, grh_poly_vector, grh_cm_type_2, grh_letter_minor, grh_paired_det_prod]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "realPairWeil_mem_span_pairedDetProd"
  module: "Lib.Weil.Fock.ReproducingFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/ReproducingFormula.lean"
  lines: "64-75"
---

## Statement

Let $`E`$ be a CM field with a chosen [CM type](../definitions/grh_cm_type_2.md), so that for each infinite place $`w`$ of $`E`$ the chosen embedding $`\Phi_w : E \to \mathbb{C}`$ induces $`w`$. Let $`p, q, n'`$ be finite index sets, let $`i : p \to n'`$, let $`Y \in M_{n'}(E)`$ be invertible, let $`d \in \mathbb{N}`$, let $`\gamma`$ be an integer weight tuple indexed by the infinite places of $`E`$, and let $`y \in G_\infty(E, 1)`$ be a definite unitary element. Write $`\mathrm{inl} : p \to p \sqcup q`$ for the inclusion of the first summand.

Let $`P = \prod_w \prod_{0 \le k < d} \mathrm{letterMinor}(w, i, \mathrm{inl})`$, where the [letter minor](../definitions/grh_letter_minor.md) takes the determinant of the submatrix of variables selected by $`i`$ and $`\mathrm{inl}`$. Use the [real dual-pair Weil representation](../definitions/grh_real_pair_weil.md) with $`s=+1`$ on $`p`$, $`s=-1`$ on $`q`$, $`s'\equiv +1`$ on $`n'`$, and weights $`(\gamma, 0)`$. At $`(1,y)`$ it sends the [Fock polynomial vector](../definitions/grh_poly_vector.md) of $`P`$ into the $`\mathbb{C}`$-linear span of the vectors

```math
\mathrm{polyVector}\!\left(\mathrm{pairedDetProd}\bigl(X_{w, \cdot, \mathrm{inl}(\cdot)},\, (w, k) \mapsto (\Phi_w(Y))_{I(w, k), \cdot}\bigr)\right)
```

where the [paired determinant product](../definitions/grh_paired_det_prod.md) is evaluated for every family $`I`$ of row-index maps $`I(w, k) : p \to n'`$, with one map for each infinite place $`w`$ of $`E`$ and each $`k \in \mathbb{N}`$ with $`k < d`$.

## Proof

For each infinite place $`w`$, since $`Y`$ is invertible over $`E`$, $`\Phi_w(Y)`$ is invertible over $`\mathbb{C}`$, so we may choose a matrix $`M_w`$ with $`M_w \Phi_w(Y) = y_w^{\mathsf{T}}`$. By the [action of the real dual-pair Weil representation on polynomial vectors](../assets/grh_real_pair_weil_poly_vector.md), the action at $`(1, y)`$ applies a scalar factor and replaces each indeterminate $`X_{w, i(a), \mathrm{inl}(b)}`$ in each $`p \times p`$ minor by $`\sum_k y_{w, k, i(a)} X_{w, k, \mathrm{inl}(b)} = \sum_c M_{w, i(a), c} \sum_k \Phi_w(Y_{c, k}) X_{w, k, \mathrm{inl}(b)}`$. Expanding each determinant by multilinearity in its rows and then expanding the product of sums over $`(w, k)`$ expresses the resulting polynomial as a $`\mathbb{C}`$-linear combination of the paired determinant products indexed by $`I`$, so its Fock polynomial vector lies in their $`\mathbb{C}`$-span.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/ReproducingFormula.lean#L64-L75)

```lean
lemma realPairWeil_mem_span_pairedDetProd i {Y : Matrix n' n' E} (hY : IsUnit Y) d γ y :
  realPairWeil (s := 1 ⊕ᵥ -1) (s' := 1) γ 0 (1, y) (polyVector _ (∏ w, ∏ _ : Fin d,
  letterMinor w i (@inl p q))) ∈ span ℂ (.range fun I : _ → Fin d → _ ↦
  polyVector _ (pairedDetProd (X ⟨·, ·, inl ·⟩) fun w k ↦ (Y.map (Φ w)).submatrix (I w k) id)) := by
  choose M e using fun w ↦ (hY.map (Φ w).mapMatrix).unit.mulRight.surjective (y w).1.1ᵀ
  rw [realPairWeil_polyVector]; simp_rw [map_prod]; rw [prod_congr _ _ fun w ↦
    prod_congr _ _ fun _ ↦ .trans ?_ ((detRowAlternating.restrictScalars ℂ).map_sum fun a c ↦
    M w (i a) c • fun b ↦ ∑ k, C (Φ w (Y c k)) * X (w, k, inl b))]
  simp_rw [MultilinearMap.map_smul_univ, Fintype.prod_sum, prod_smul]
  aesop (add safe sum_mem)
  simp [← ext_iff, mul_apply] at *; congr with
  all_goals simp [← e, sum_smul, mul_smul, C_mul', smul_sum] <;> rw [sum_comm]
```
