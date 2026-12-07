---
type: lemma
title: "Effect of raising the weights on an upper set of indices"
status: draft
source:
  kind: note
depends_on: [grh_weight_minors_eq_det_zpow_mul_prod]
uses_definitions: [grh_weight_minors, grh_principal_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightMinors_add_ite"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "55-62"
  statement_hash: "28f705408cd9"
  proof_hash: "4986fc0024ab"
---

## Statement

Let $`I`$ be a finite index set, let $`w\colon I\to\mathbb Z`$, let $`X`$ be an $`I\times I`$ complex matrix, let $`P\subseteq I`$, and let $`c\in\mathbb Z`$. Assume that $`\det X\ne 0`$, that $`c\ge 0`$, and that $`w(j)\le w(i)`$ for every $`i\in P`$ and $`j\in I\setminus P`$. Write $`\Delta_S(X)=\det X[S,S]`$ for the [principal minor](../definitions/grh_principal_minor.md) on $`S`$, with $`\Delta_\varnothing(X)=1`$. For an integer weight function $`v`$ on $`I`$, let $`m_v(X)`$ be the [weight minors](../definitions/grh_weight_minors.md)

```math
m_v(X)=\prod_{t\in\mathbb Z}\frac{\Delta_{\{i\in I:t\le v(i)\}}(X)}{\begin{cases}\det X,&t\le 0,\\1,&t>0.\end{cases}}
```

The product is taken over the factors different from $`1`$. Let $`w'(i)=w(i)+c`$ for $`i\in P`$ and $`w'(i)=w(i)`$ for $`i\notin P`$. Then

```math
m_{w'}(X)=m_w(X)\,\Delta_P(X)^c,
```

where the exponent on the principal minor is the integer exponent and the zeroth power is $`1`$, including for a vanishing minor.

## Proof

Since $`\det X\ne0`$, each weight minor is the finite product formula $`m_v(X)=(\det X)^{a}\prod_{a< t\le b}\Delta_{\{i:t\le v(i)\}}(X)`$ for any integer bounds $`a\le v\le b`$. If $`P=\varnothing`$ there is nothing to prove. Otherwise put $`r=\min_Pw`$. The ordering hypothesis gives $`w\le r`$ off $`P`$, so the level sets of $`w'`$ are those of $`w`$ for $`t\le r`$, equal $`P`$ for the $`c`$ thresholds $`r< t\le r+c`$, and are the level sets of $`w`$ at $`t-c`$ for $`t>r+c`$. Comparing the two finite products after the shift $`t\mapsto t-c`$ on the last range gives $`m_{w'}(X)=m_w(X)\Delta_P(X)^c`$, with $`\Delta_P(X)^0=1`$ when $`c=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L55-L62)

```lean
/-- For invertible x, an integer c ≥ 0 and a set p of indices with w_j ≤ w_i for i in p, j not
in p: adding c to the entries of w on p multiplies m_w(x) by the c-th power of the principal
minor on p. -/
lemma weightMinors_add_ite (hc : 0 ≤ c) (h : ∀ i j, p i → ¬p j → w j ≤ w i) :
    weightMinors (fun i ↦ w i + ite (p i) c 0) x = weightMinors w x * principalMinor x p ^ c := by
  obtain ⟨B⟩ := Finite.exists_le |w|
  obtain ⟨m, ⟨⟩⟩ := exists_minimal (insert_nonempty B (image w {i | p i}))
  rw [weightMinors_eq_det_zpow_mul_prod hx (-|B|) (B + c), weightMinors_eq_det_zpow_mul_prod hx _ B,
    mul_assoc, ← (Ioc m (m + c)).prod_sdiff, (Ioc
   ..).prod_eq_pow_card, prod_nbij' ((· ⊓ m) ⊔ (· - c)) fun t ↦ t + ite (m < t) c 0, ← zpow_natCast]
  all_goals intros; congr; simp at *; grind
```
