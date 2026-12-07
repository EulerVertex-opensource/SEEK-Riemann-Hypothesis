---
type: lemma
title: "Crapo’s complementation criterion for finite modular lattices"
status: draft
source:
  kind: note
depends_on: [lib_crapo_complementation_theorem]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "Hall.crapo_complementation"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "53-58"
  statement_hash: "8b326190953f"
  proof_hash: "af11ba5e60fa"
---

## Statement

Let $`L`$ be a finite modular lattice with bottom $`\bot`$ and top $`\top`$, and let $`\mu\colon L\to\mathbb C`$. Suppose that for every $`X\in L`$ with $`X\ne\bot`$,

```math
\sum_{U\in L,\,U\le X}\mu(U)=0,
```

and that $`\mu(\top)\ne 0`$. Then for every $`W\in L`$ there exists $`C\in L`$ such that $`W\wedge C=\bot`$ and $`W\vee C=\top`$.

## Proof

Let $`\mu_L`$ be the Möbius function of $`L`$, so that $`\mu_L(\bot,\bot)=1`$ and $`\sum_{U\le X}\mu_L(\bot,U)=0`$ for $`X\ne\bot`$. The function $`f=\mu-\mu(\bot)\,\mu_L(\bot,\cdot)`$ satisfies $`f(\bot)=0`$ and $`\sum_{U\le X}f(U)=0`$ for every $`X\ne\bot`$, so by induction on $`X`$ (each sum determines $`f(X)`$ from the values below $`X`$) $`f=0`$. Hence
```math
\mu(\top)=\mu(\bot)\,\mu_L(\bot,\top),
```
and $`\mu(\top)\ne0`$ gives $`\mu_L(\bot,\top)\ne0`$. This is the only difference from [Crapo's complementation theorem](../library/stanley_enumerative_combinatorics/assets/lib_crapo_complementation_theorem.md), which is stated for the Möbius function itself; it then shows that $`L`$ is complemented, so every $`W\in L`$ has some $`C`$ with $`W\wedge C=\bot`$ and $`W\vee C=\top`$. Modularity of $`L`$ is not used.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalFunction.lean#L53-L58)

```lean
lemma crapo_complementation {L} [Lattice L] [BoundedOrder L] [IsModularLattice L] [Fintype L] {μ :
  L → ℂ} (M : ∀ X ≠ ⊥, ∑ U with U ≤ X, μ U = 0) (h : μ ⊤ ≠ 0) (W : L) : IsComplemented W :=
  (exists_maximal_of_wellFoundedGT _ ⟨⊥, by simp⟩).imp fun C ⟨d, m⟩ ↦ ⟨d,
  codisjoint_iff_le_sup.2 (by_contra (h ∘ (wellFounded_lt.1 ⊤).rec fun U _ _ _ ↦ by rw [← M U,
  ← @sum_sdiff L _ {A | A ≤ U ⊓ (W ⊔ C)}, M, sum_eq_single U] <;> grind [Ne.lt_of_le, disjoint_iff,
  le_sup_left, le_sup_right, le_inf_iff, d.disjoint_sup_right_of_disjoint_sup_left (c := U)]))⟩
```
