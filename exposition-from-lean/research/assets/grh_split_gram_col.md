---
type: lemma
title: "Columns of the split Gram matrix at hyperbolic indices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_of, grh_opposite_index, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "splitGram_col"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "168-169"
  statement_hash: "1528d714100c"
  proof_hash: "80c2277660d0"
---

## Statement

Let $`A`$ be a commutative ring and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`M=\kappa\sqcup\{z\}`$, with $`z`$ the extra middle index, and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. Denote the two outer indices with label $`a`$ by $`e_a`$ and $`e_a^*`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}\colon I\to\mathbb N`$ takes the value $`a`$ at $`e_a`$ and $`e_a^*`$, the value $`\varrho+1`$ on $`\kappa`$, and the value $`\varrho`$ at $`z`$. The [opposite index](../definitions/grh_opposite_index.md) $`i\mapsto i^{\mathrm{op}}`$ exchanges $`e_a`$ and $`e_a^*`$ for every $`a`$ and fixes $`M`$ pointwise.

Let $`T`$ be any $`M\times M`$ matrix over $`A`$. Its [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is indexed by $`I`$ in both coordinates. It has $`T`$ in the middle diagonal block, identity matrices in the two blocks pairing the first and last summands, and zeros in all remaining blocks. For every $`i\in I`$ with $`\mathrm{fl}(i)<\varrho`$, the $`i`$th column of $`J_T`$ is the function on $`I`$ with value $`1_A`$ at $`i^{\mathrm{op}}`$ and value $`0_A`$ at every other index.

## Proof

By the formula for the split Gram matrix entries at hyperbolic indices, $`(J_T)_{j,i}`$ is $`1_A`$ if $`j^{\mathrm{op}}=i`$ and $`0_A`$ otherwise. Since the opposite index map is an involution, $`j^{\mathrm{op}}=i`$ holds exactly when $`j=i^{\mathrm{op}}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L168-L169)

```lean
@[simp] lemma splitGram_col : ∀ i, floorOf i < 𝔰.ϱ → T.splitGram.col i =
  Pi.single (oppositeIndex i) 1 := by simp
```
