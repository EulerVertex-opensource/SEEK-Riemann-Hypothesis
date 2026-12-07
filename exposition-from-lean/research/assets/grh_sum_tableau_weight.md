---
type: lemma
title: "The sum of the tableau weights equals the number of entries"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_tableau_weight, grh_rank_at, grh_std_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_tableauWeight"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "25-26"
  statement_hash: "1afcbfb988c9"
  proof_hash: "0d2690e11dff"
---

## Statement

Let $`\Phi`$ be a set, let $`(n_\sigma)_{\sigma\in\Phi}`$ be a family of finite sets, and let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$. Set $`N_\sigma=|n_\sigma|`$. Let $`i`$ be a family choosing, for each $`\sigma\in\Phi`$, a filling from the set $`\mathcal T^{\mathrm{std}}(n_\sigma,N_\sigma,\kappa(\sigma))`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md). Write $`T_\sigma(h,j,s)\in n_\sigma`$ for the entry of the underlying filling at height $`0\le h< N_\sigma`$, column $`0\le j<\kappa(\sigma)(h)`$, and position $`0\le s< h`$. For every $`\tau\in\Phi`$, with the [tableau weight](../definitions/grh_tableau_weight.md) $`\mathrm{wt}_i(\tau,a)`$ denoting the number of entries of $`T_\tau`$ equal to $`a\in n_\tau`$, the following equality holds in $`\mathbb N`$.

```math
\sum_{a\in n_\tau}\mathrm{wt}_i(\tau,a)
=\sum_{0\le h< N_\tau} h\,\kappa(\tau)(h).
```

## Proof

Both sides count the entries of $`T_\tau`$: the left side by their value, the right side by column, since there are $`\kappa(\tau)(h)`$ columns of height $`h`$, each with $`h`$ entries.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L25-L26)

```lean
/-- For a family i of chosen standard fillings and a place τ, the total number of entries of
i_τ, summed over all rows a, equals Σ_{h<|n_τ|} h·κ_τ(h). -/
lemma sum_tableauWeight τ : ∑ a, tableauWeight i τ a = ∑ h ∈ range (rankAt n τ), h * κ τ h := by
  simp [sum_comm, sum_range, mul_comm]
```
