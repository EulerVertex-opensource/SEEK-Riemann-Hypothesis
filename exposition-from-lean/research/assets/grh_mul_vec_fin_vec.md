---
type: lemma
title: "Adelic matrix multiplication on embedded finite adelic vectors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_a, grh_fin_vec_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mulVec_finVec"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "58-59"
  statement_hash: "f45743a84e14"
  proof_hash: "9a632f6fa6e0"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_{E,f}`$ for its finite adele ring and $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the [ring attached](../definitions/grh_a.md) to $`E`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Let $`\alpha\in\mathbb A_{E,f}^\times`$ be the unit supplied by the Weil data, viewed as an element of $`\mathbb A_{E,f}`$. For any index set $`K`$ and vector $`x:K\to\mathbb A_{E,f}`$, let $`\lambda_f(x)`$ be the [vector](../definitions/grh_fin_vec_2.md) with $`\lambda_f(x)_k=(0,\alpha x_k)`$. Let $`I`$ be an arbitrary row index set and $`J`$ a finite column index set. For every $`I\times J`$ matrix $`m`$ over $`\mathbb A_E`$ and every $`y:J\to\mathbb A_{E,f}`$, let $`m_f`$ be the matrix obtained by taking the second component of each entry of $`m`$. Then
```math
m\,\lambda_f(y)=\lambda_f(m_f y)
```
as vectors indexed by $`I`$ with entries in $`\mathbb A_E`$. Matrix–vector multiplication sums over all of $`J`$, with the empty sum equal to zero.

## Proof

Ring operations in $`\mathbb A_E`$ are componentwise, so the $`i`$th entry of $`m\,\lambda_f(y)`$ has archimedean component $`0`$ and finite component $`\sum_{j\in J}(m_f)_{ij}\,\alpha y_j=\alpha(m_fy)_i`$. This is the $`i`$th entry of $`\lambda_f(m_fy)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L58-L59)

```lean
lemma _root_.mulVec_finVec {n₁} [Fintype n₁] (m : Matrix n n₁ (𝔸 E)) y : m *ᵥ finVec y = finVec
    (m.map (·.2) *ᵥ y) := by ext <;> simp [mulVec_eq_sum, Finset.mul_sum, mul_assoc]
```
