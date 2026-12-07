---
type: lemma
title: "Split Gram matrix entries at hyperbolic indices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_of, grh_opposite_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "splitGram_eq_ite_oppositeIndex"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "40-41"
  statement_hash: "0b077e55a8db"
  proof_hash: "7db69aad003b"
---

## Statement

Let $`A`$ be a commutative ring and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. Denote the indices of the two outer copies by $`e_a`$ and $`e_a^*`$, respectively. Let $`T`$ be an arbitrary $`M\times M`$ matrix over $`A`$, and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md) on $`I`$. The [floor](../definitions/grh_floor_of.md) is $`\mathrm{fl}(e_a)=\mathrm{fl}(e_a^*)=a`$, $`\mathrm{fl}(k)=\varrho+1`$ for $`k\in\kappa`$, and $`\mathrm{fl}(z)=\varrho`$. The [opposite index](../definitions/grh_opposite_index.md) $`i\mapsto i^{\mathrm{op}}`$ exchanges $`e_a`$ and $`e_a^*`$ for each $`a`$ and fixes every index in $`M`$.

For every $`i,j\in I`$, if $`\mathrm{fl}(i)<\varrho`$ or $`\mathrm{fl}(j)<\varrho`$, then

```math
J_T(i,j)=\begin{cases}
1_A & \text{if }i^{\mathrm{op}}=j,\\
0_A & \text{otherwise.}
\end{cases}
```

## Proof

Middle indices have floor at least $`\varrho`$, so one of $`i,j`$ lies in an outer block. In the block form of $`J_T`$, the only nonzero entries in the rows and columns of the outer blocks are the $`1_A`$ of the two identity blocks, at the pairs $`(e_a,e_a^*)`$ and $`(e_a^*,e_a)`$. These are exactly the pairs with $`i^{\mathrm{op}}=j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L40-L41)

```lean
@[simp] lemma splitGram_eq_ite_oppositeIndex : ∀ i j, floorOf i < 𝔰.ϱ ∨ floorOf j < 𝔰.ϱ →
  T.splitGram i j = ite (oppositeIndex i = j) 1 0 := by simp [splitGram]
```
