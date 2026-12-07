---
type: lemma
title: "The $q$-binomial theorem for subspaces"
status: draft
source:
  kind: note
depends_on: [lib_q_binomial_theorem]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "q_binomial_submodule"
  module: "Lib.Adelic.Adeles.IdeleHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/IdeleHilbert90.lean"
  lines: "38-52"
  statement_hash: "4a0f74c05a1a"
  proof_hash: "ecb4dcecd290"
---

## Statement

Let $`n`$ be a finite index set, possibly empty, and let $`k`$ be a finite field with $`q=|k|`$. For every $`k`$-linear subspace $`W`$ of the space $`k^n`$ of functions $`n\to k`$ and every $`X\in\mathbb C`$,
```math
\sum_{U\le W}(-X)^{\dim_k U}\,q^{\binom{\dim_k U}{2}}
=\prod_{\ell=0}^{\dim_k W-1}(1-q^\ell X).
```
The sum ranges over all $`k`$-linear subspaces of $`W`$, including the zero subspace and $`W`$ itself. The powers of $`q`$ are viewed in $`\mathbb C`$, and the product is $`1`$ when $`\dim_k W=0`$.

## Proof

Let $`m=\dim_kW`$. The cited $`q`$-binomial [theorem](../library/stanley_enumerative_combinatorics/assets/lib_q_binomial_theorem.md) is a polynomial identity, so it may be evaluated at $`q=|k|`$ and $`x=-X`$, giving
```math
\prod_{\ell=0}^{m-1}(1-q^\ell X)=\sum_{j=0}^{m}q^{\binom j2}\binom mj_q(-X)^j,
```
since $`j(j-1)/2=\binom j2`$. The statement differs from this only in that the coefficient of $`(-X)^j`$ appears as a count of subspaces. Grouping the subspaces $`U\le W`$ by their dimension $`j`$, the left side of the statement equals $`\sum_{j=0}^m N_j(-X)^jq^{\binom j2}`$, where $`N_j`$ is the number of $`j`$-dimensional subspaces of $`W`$. By the standard count of subspaces of an $`m`$-dimensional vector space over a field with $`q`$ elements, $`N_j=\binom mj_q`$, which gives the identity. For $`m=0`$ both sides equal $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/IdeleHilbert90.lean#L38-L52)

```lean
/-- The q-binomial theorem for subspaces: for a subspace W of a finite vector space over a field
with q elements, ∑_{U ⊆ W} (−X)^{dim U} q^{binom(dim U, 2)} = ∏_{l < dim W} (1 − q^l X) for
X ∈ ℂ. -/
lemma q_binomial_submodule n k [Finite n] [Field k] [Finite k] (W : Submodule k (n → k)) X :
    ∑ U with U ≤ W, heckePolyCoeff X U = trivialHecke (.card k) (finrank k W) X :=
  ((@le_iff_reflTransGen_covBy _ _
  Fintype.toLocallyFiniteOrder ⊥ W).1 bot_le).rec (by simp [filter_eq', heckePolyCoeff]) @fun H W _
  ⟨⟨l, n⟩, h⟩ ih ↦ have m U {v} (a : U ≤ W) (c : v ∈ U ∧ v ∉ U ⊓ H) : U ⊓ H ⊔ k ∙ v = U := by rw [
    inf_sup_assoc_of_le, eq_of_le_of_not_lt _ (h (left_lt_sup.2 _))] <;> aesop
  by rw [← sum_sdiff, ih, sum_congr rfl, (fun t ↦ @sum_comm' _ _ _ _ _ t (t W) ({U | U ≤ W ∧ · ∈
    U})) (fun U ↦ Set.toFinset (U \ ↑(U ⊓ H))) (by simp; tauto), sum_congr rfl fun v _ ↦ (sum_nbij'
    (· ⊓ H) (· ⊔ k ∙ v) _ _ _ _ (by tauto)).trans (ih ▸ mul_sum _ _ (-X / (Nat.card k - 1))).symm]
    <;> intros <;> simp_all [(disjoint_span_singleton_of_notMem _).symm.eq_bot,
    l.trans', -Submodule.coe_inf,
    prod_range_succ, heckePolyCoeff, Nat.choose, fun U a b ↦ have ⟨_, c⟩ := Set.not_subset.1 b
    m U a c ▸ finrank_sup_span_singleton c.2, congr(finrank k $(inf_of_le_right l)),
    sup_inf_assoc_of_le, ↓@card_eq_pow_finrank k (Set.Elem _), cast_card_sdiff,
    Submodule.mem_sup_right, subset_iff] <;> field [Fintype.one_lt_card.ne']
```
