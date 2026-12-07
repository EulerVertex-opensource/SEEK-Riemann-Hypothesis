---
type: lemma
title: "Cardinality bound for the row index set"
status: draft
source:
  kind: note
depends_on: [grh_block_index_card]
uses_definitions: [grh_data_y, grh_data_n, grh_row_index, grh_data_u3f1, grh_init_index, grh_data_x, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_Y_le"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "20-21"
  statement_hash: "95808d02ba66"
  proof_hash: "b9bfe5518cf8"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`m`$ for the number of theta lifts and $`r`$ for the row rank, and set $`k=\max(r+1-m,0)`$, $`t=5r`$, and $`n_i=k+i(t+1)`$ for $`i\in\mathbb N`$. Let $`I_{Y_j}`$ be the [basis index set](../definitions/grh_data_y.md) of the [chosen space](../definitions/grh_space_y.md) $`Y_j`$. This index set is the disjoint union of the initial [row index set](../definitions/grh_row_index.md) $`I_Y`$ and $`j`$ copies of $`\{u\in\mathbb N:u< t\}`$. For every $`j\in\mathbb N`$ with $`j\le m`$,

```math
|I_{Y_j}|\le n_m.
```

## Proof

Put $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$, the [truncated half-count of lifts](../definitions/grh_data_u3f1.md). Since $`n_0=k`$, the definitions of the [initial basis indices](../definitions/grh_init_index.md) and of the [basis index set](../definitions/grh_data_x.md) $`I_{X_0}`$ give $`I_{X_0}`$ as $`\{0,\dots,\max(k-1,0)-1\}`$ with one extra point. The middle block of the [Bessel basis index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ adds one more point, and its two outer blocks each have $`\varrho`$ indices. Thus

```math
|I_Y|=2\varrho+\max(k-1,0)+2.
```

The requirement on $`D`$ that $`m`$ is a power of two gives $`m=2^{e+1}`$ for some $`e\in\mathbb N`$. Hence $`\lfloor m/2\rfloor=2^e\ge1`$, so $`2\varrho+2=2\cdot 2^e=m`$. It follows that $`|I_Y|=m+\max(k-1,0)\le m+k`$, including when $`k=0`$.

By [the cardinality of the block index set](grh_block_index_card.md), the $`j`$ copies of $`\{u:u< t\}`$ contribute $`jt`$ indices. Multiplication by the natural number $`t`$ preserves $`j\le m`$, so

```math
|I_{Y_j}|=|I_Y|+jt\le k+m+mt=k+m(t+1)=n_m.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L20-L21)

```lean
lemma Data.card_Y_le {j} (hj : j ≤ D.m) :
    Fintype.card (D.Y j) ≤ D.n D.m := by simp [n]; grw [hj]; grind
```
