---
type: lemma
title: "Cardinality bound for an apt auxiliary pair"
status: draft
source:
  kind: note
depends_on: [grh_le_m]
uses_definitions: [grh_is_apt, grh_data_n, grh_data_t, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_rank_diff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsApt.card_le"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "64-65"
  statement_hash: "fe8bd841dd2f"
  proof_hash: "4c4c2b73e79d"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with associated CM field $`E`$. Let $`I`$ and $`J`$ be finite sets and $`O`$ an [auxiliary pair](../definitions/grh_aux_pair_2.md) over $`E`$ indexed by $`I`$ and $`J`$, in that order. For each $`i`$ in the index set $`I_{\mathrm{ch}}`$ of the chosen places of $`O`$, let $`c_i`$ be a polynomial over the residue field of the completion of $`E`$ at the chosen place $`w^{\mathrm{ch}}_i`$. Let $`\vartheta`$ be a twist of $`D`$. Let $`m`$ be the number of theta lifts and $`r_D`$ the rank of $`D`$, and put $`t=5r_D`$ and $`k=\max\{r_D+1-m,0\}`$, where the expression inside the maximum uses integer subtraction. For $`j\in\mathbb N`$ set $`n_j=k+j(t+1)`$. If $`O`$ and $`c`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$, then

```math
|J|\le 2n_m.
```

## Proof

The defining conditions of an auxiliary pair give $`|I|<|J|`$, so the natural-number subtraction in the [rank difference](../definitions/grh_rank_diff.md) $`\Delta_O`$ is the ordinary difference $`|J|-|I|`$. The rank condition in the definition of aptness gives $`|I|\le r_D`$ and $`|J|-|I|\le t`$. Adding these bounds and using $`r_D\le 5r_D=t`$ yields

```math
|J|=|I|+(|J|-|I|)\le r_D+t\le 2t.
```

By [the lower bound](grh_le_m.md) for $`m`$, $`m\ge 10000`$, hence $`m\ge 1`$. Since $`k\ge 0`$ and $`t+1\ge 0`$, we have

```math
n_m=k+m(t+1)\ge m(t+1)\ge t+1\ge t.
```

Multiplying the last bound $`t\le n_m`$ by $`2`$ gives $`|J|\le 2t\le 2n_m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L64-L65)

```lean
lemma card_le : IsApt O c ϑ → Fintype.card n ≤ 2 * D.n D.m := by
  grind [IsApt, Data.n, mul_le_mul_left D.le_m D.t]
```
