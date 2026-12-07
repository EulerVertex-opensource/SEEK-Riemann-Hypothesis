---
type: lemma
title: "Tableau weight bound and its equality case"
status: draft
source:
  kind: note
depends_on: [grh_tableau_col_injective]
uses_definitions: [grh_tableau_weight, grh_diagram_weight, grh_rank_at, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_tableauWeight_le"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "31-38"
  statement_hash: "a68baf8a31f6"
  proof_hash: "7fd2c9670f23"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$, and let $`\kappa:\Phi\times\mathbb N\to\mathbb N`$. Write $`N_\tau=|n_\tau|`$ and $`\kappa_\tau(h)=\kappa(\tau,h)`$. Let $`i\in I_{n,\kappa}`$ be a [family of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). Thus, for each $`\tau`$, $`i_\tau`$ belongs to the set $`\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md), the fixed set selected by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md) with data $`(n_\tau,N_\tau,\kappa_\tau)`$. Its underlying filling has entries $`i_\tau(h,j,s)\in n_\tau`$ for $`0\le h< N_\tau`$, $`0\le j<\kappa_\tau(h)`$, and $`0\le s< h`$, with all indices natural numbers.

For any $`\tau\in\Phi`$ and any finite subset $`A\subseteq n_\tau`$, put $`m=|A|`$. Let $`\mathrm{wt}_i(\tau,a)`$ be the [tableau weight](../definitions/grh_tableau_weight.md), the number of entries of $`i_\tau`$ equal to $`a`$, and let $`\lambda_{N,\kappa}(\tau,x)=\sum_{x< h< N_\tau}\kappa_\tau(h)`$ for $`x\in\mathbb N`$ be the [diagram weight](../definitions/grh_diagram_weight.md). Then
```math
\sum_{a\in A}\mathrm{wt}_i(\tau,a)\le \sum_{0\le x< m}\lambda_{N,\kappa}(\tau,x).
```
If the reverse inequality holds, then for every $`h,j,s`$ in the indicated index ranges, $`h\le m`$ implies $`i_\tau(h,j,s)\in A`$.

## Proof

By [injectivity of each column of a standard tableau family](./grh_tableau_col_injective.md), a column of height $`h`$ has at most $`\min(h,m)`$ entries in $`A`$, so the left side is at most $`\sum_{h< N_\tau}\kappa_\tau(h)\min(h,m)`$, which equals $`\sum_{x< m}\lambda_{N,\kappa}(\tau,x)`$ after interchanging the sums over $`x`$ and $`h`$. If equality holds, every column attains its bound $`\min(h,m)`$, so each column with $`h\le m`$ has all its entries in $`A`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L31-L38)

```lean
/-- For a set A of rows at τ, the number of entries of i_τ lying in A is at most Σ_{j<|A|}
λ(τ,j), where λ(τ,j) = Σ_{j<h<|n_τ|} κ_τ(h); if equality holds, all entries of columns of
height at most |A| lie in A. -/
lemma sum_tableauWeight_le τ A : A.sum (tableauWeight i τ ·) ≤ (range #A).sum
  (diagramWeight (rankAt n) κ ⟨τ, ·⟩) ∧ (∑ x ∈ range #A, (diagramWeight (rankAt n) κ) (τ, x) ≤
  A.sum (tableauWeight i τ ·) → ∀ h j s, h.1 ≤ #A → (i τ).1 h j s ∈ A) := by
  have c (p : Σ h, Fin (κ ..)) := le_min (card_le_card_of_injOn (t := A) _
    (mem_filter_univ · |>.1) (tableau_col_injective i τ _ p.2).injOn) (card_le_univ _)
  simpa [-mem_range, mul_comm, Fintype.sum_sigma, sum_range (n := rankAt ..), sum_comm] using
    And.intro (sum_mono c) fun e h j s _ ↦ card_filter_eq_iff.1
    (congr($((Pi.le_def.2 c).eq_of_not_lt ((sum_strictMono ·).mt e)) ⟨h, j⟩).trans (by simpa)) s
```
