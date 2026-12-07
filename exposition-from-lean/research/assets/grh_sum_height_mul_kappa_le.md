---
type: lemma
title: "Bound on the height-weighted column count"
status: draft
source:
  kind: note
depends_on: [grh_card_x]
uses_definitions: [grh_data_x, grh_data_kappa, grh_data_a, grh_tops]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.sum_height_mul_kappa_le"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "211-212"
  statement_hash: "b79291df4fcb"
  proof_hash: "e5bdb8d74fcf"
---

## Statement

Let $`P`$ be a parameter record and $`D\in\mathrm{Data}(P)`$ be admissible data. For every infinite place $`\tau\in\Phi_D`$ of the field $`E`$ of $`D`$, the [column multiplicities](../definitions/grh_data_kappa.md) $`\kappa_\tau(h)`$ satisfy

```math
\sum_{\substack{h\in\mathbb N\\ h<|X_0|}} h\,\kappa_\tau(h)\le a.
```

Here $`|X_0|`$ is the cardinality of the basis index set at level zero, $`a`$ is the [natural number](../definitions/grh_data_a.md) $`a`$ of $`D`$, and the sum and inequality are in $`\mathbb N`$.

## Proof

Fix $`P`$, $`D`$, and $`\tau`$. By the [cardinality of the basis index set](grh_card_x.md), the cardinality of $`X_0`$ is $`n_0`$. The rank formula $`n_j=k+j(t+1)`$ gives $`n_0=k`$, so every height in the sum satisfies $`h< k`$.

If a height in the sum satisfies $`h\ne 1`$, then the first branch of the definition of $`\kappa_\tau`$ does not apply. Since $`h< k`$, both the branch for $`h=k`$ and the branch requiring $`k< h`$ are excluded. Thus $`\kappa_\tau(h)=0`$. At height $`1`$, the first branch applies and gives $`\kappa_\tau(1)=a`$ if $`\tau\in \mathrm{Tops}`$, the set of [infinite places with trivial class modulo](../definitions/grh_tops.md) $`N_0`$, and $`0`$ otherwise.

Consequently, if $`1< k`$ and $`\tau\in \mathrm{Tops}`$, the sum consists of the contribution $`1\cdot a=a`$ and zero contributions at all other heights. In every other case all contributions vanish, including when the index set is empty. The sum is therefore either $`a`$ or $`0`$, both of which are at most $`a`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L211-L212)

```lean
lemma sum_height_mul_kappa_le τ : ∑ h ∈ range (Fintype.card (D.X 0)), h * D.κ τ h ≤ D.a := by
  grind [sum_eq_ite 1, card_X, n, κ]
```
