---
type: lemma
title: "Parity of the grid index cardinality"
status: draft
source:
  kind: note
depends_on: [grh_block_index_card, grh_card_grid_index, grh_r_odd, grh_t_odd]
uses_definitions: [grh_grid_index, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_gridIndex_mod_two"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "105-106"
  statement_hash: "57bf99bd48e9"
  proof_hash: "c30d6a1e32d3"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible data record](../definitions/grh_data_2.md) for $`P`$. For every Boolean $`z`$ and all $`i,j\in\mathbb N`$, with $`0\in\mathbb N`$, the finite [index set of the grid node](../definitions/grh_grid_index.md) $`I_z(i,j)`$ satisfies

```math
|I_z(i,j)|\bmod 2=
\begin{cases}
0,&z=\mathrm{true},\\
(i+j+1)\bmod 2,&z=\mathrm{false}.
\end{cases}
```

## Proof

Let $`r`$ and $`t`$ be the natural numbers $`r`$ and $`t`$ of $`D`$, and let $`\varepsilon=1`$ when $`z=\mathrm{true}`$ and $`\varepsilon=0`$ when $`z=\mathrm{false}`$. By the [cardinality of a grid node's index set](grh_card_grid_index.md),

```math
|I_z(i,j)|=r+\varepsilon+i(t+\varepsilon)+j\max(t-\varepsilon,0),
```

where the maximum expresses truncated natural-number subtraction. Since $`r`$ [is odd](grh_r_odd.md) and $`t`$ [is odd](grh_t_odd.md), there are $`a,b\in\mathbb N`$ with $`r=2a+1`$ and $`t=2b+1`$.

If $`z=\mathrm{true}`$, then $`t\ge 1`$, so the truncated difference $`t-1`$ equals $`2b`$. Substituting into the cardinality formula gives

```math
|I_{\mathrm{true}}(i,j)|=2\bigl(a+1+i(b+1)+jb\bigr),
```

which has remainder $`0`$ modulo $`2`$. If $`z=\mathrm{false}`$, the cardinality formula gives

```math
|I_{\mathrm{false}}(i,j)|=r+(i+j)t=(i+j+1)+2\bigl(a+(i+j)b\bigr).
```

Adding a multiple of $`2`$ leaves the remainder modulo $`2`$ unchanged, so this cardinality has remainder $`(i+j+1)\bmod 2`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L105-L106)

```lean
lemma card_gridIndex_mod_two z i j : card (D.GridIndex z i j) % 2 = ite z 0 ((i + j + 1) % 2) := by
  induction i <;> induction j <;> grind
```
