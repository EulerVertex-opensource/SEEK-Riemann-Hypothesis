---
type: definition
title: "Embedding of the first block into an iterated disjoint union"
status: draft
depends_on: [grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BlockIndex.firstBlock"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "234-235"
  statement_hash: "416be7be1a71"
  proof_hash: "54531b3b5df2"
---

## Statement

Let $`S`$ and $`T`$ be sets. Set $`B_0=S`$ and $`B_{j+1}=B_j\sqcup T`$ for each $`j\in\mathbb N`$, where $`\sqcup`$ denotes the tagged disjoint union. Thus $`B_j`$ is the [iterated disjoint union](grh_block_index.md) $`S\sqcup T^{\sqcup j}`$, with each new copy of $`T`$ appended on the right.

For every $`j\in\mathbb N`$, we write $`\iota_j\colon S\hookrightarrow B_j`$ for the embedding of the first block. Its underlying function is given by

```math
\iota_0(s)=s,\qquad \iota_{j+1}(s)=\mathrm{inl}(\iota_j(s))\quad(s\in S),
```

where $`\mathrm{inl}\colon B_j\to B_j\sqcup T`$ is the left inclusion. The embedding is injective. At $`j=0`$ this is the injectivity of the identity, and at $`j+1`$ it follows by composing the injective map $`\iota_j`$ with the injective left inclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L234-L235)

```lean
/-- The inclusion of the first block S into the union of S and j copies of T. -/
def _root_.BlockIndex.firstBlock : ∀ j,
  S ↪ BlockIndex S T j | 0 => .refl _ | j + 1 => (BlockIndex.firstBlock j).trans .inl
```
