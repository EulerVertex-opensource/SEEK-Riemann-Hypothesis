---
type: lemma
title: "A module length bound from detecting evaluations"
status: draft
source:
  kind: note
depends_on: [grh_length_ker_le_add_val_det]
uses_definitions: [grh_dvr, grh_quot_span]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "length_le_of_detecting_points"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "150-155"
---

## Statement

Let $`O`$ be a [discrete valuation ring](../definitions/grh_dvr.md), $`p \in O`$, $`\Gamma`$ a type, $`m`$ a finite index type, $`B`$ an $`O`$-module equipped with an $`O`$-linear isomorphism $`e : B \xrightarrow{\sim} \mathrm{QuotSpan}(p)`$ onto the [quotient ring](../definitions/grh_quot_span.md) $`O / (p)`$, and $`Z \subseteq (\Gamma \to B)`$ an $`O`$-submodule. Let $`q : m \to \Gamma`$ and $`n : m \to \mathbb{N}`$ be families such that:
1. $`n_i \cdot z(q_i) = 0`$ for all $`z \in Z`$ and all $`i \in m`$;
2. if $`z \in Z`$ satisfies $`z(q_i) = 0`$ for all $`i \in m`$, then $`z = 0`$.

Then
```math
\mathrm{length}_O(Z) \le v_O\!\left(\prod_{i \in m} n_i\right),
```
where $`v_O = \mathrm{addVal}_O`$ is the normalized additive valuation on $`O`$.

## Proof

Consider the $`O`$-linear evaluation map $`Z \to (m \to O / (p))`$ sending $`z`$ to $`(e(z(q_i)))_{i \in m}`$. By assumption (2) and injectivity of $`e`$, this map is injective. By assumption (1), its image is contained in the kernel of the diagonal matrix $`M = \mathrm{diag}(n_i)_{i \in m}`$ acting on $`(O / (p))^m`$. By monotonicity of module length under injections and the [determinant bound on kernel length](../assets/grh_length_ker_le_add_val_det.md),
```math
\mathrm{length}_O(Z) \le \mathrm{length}_O(\ker M) \le v_O(\det M) = v_O\!\left(\prod_{i \in m} n_i\right).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L150-L155)

```lean
lemma length_le_of_detecting_points {n q : m → _} {Z : Submodule O (Γ → B)} (e : B ≃ₗ[O] QuotSpan p)
    (h : ∀ z ∈ Z, ∀ i, n i • z (q i) = 0) (h' : ∀ z ∈ Z, (∀ i, z (q i) = 0) → z = 0) :
    length O Z ≤ addVal O (∏ i, n i : ℕ) := by
  grw [Nat.cast_prod, ← det_diagonal, ← length_ker_le_addVal_det]
  apply length_le_of_injective (.restrict (pi ((e.1 ∘ₗ proj ·) ∘ q)) _) <;>
    simp_all! [funext_iff, Nat.cast_smul_eq_nsmul, ← e.map_smul, disjoint_def, diagonal]
```
