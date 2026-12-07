---
type: lemma
title: "Entrywise criterion for membership in the floor subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_of, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_floorGroup"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "86-86"
  statement_hash: "ab0d635c150a"
  proof_hash: "c633ad5401dc"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup\bigl(M\sqcup\{0,\ldots,\varrho-1\}\bigr)`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$ and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), with middle block $`T`$ and identity pairings between the two outer blocks. Write $`U(J_T)=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is the conjugate transpose.

The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}:I\to\mathbb N`$ sends each index $`a`$ in either outer copy of $`\{0,\ldots,\varrho-1\}`$ to $`a`$, the index $`z`$ to $`\varrho`$, and each index in $`\kappa`$ to $`\varrho+1`$. For every $`l\in\mathbb N`$ and every $`g\in U(J_T)`$, membership in the floor subgroup $`H_l`$ is characterized by

```math
g\in H_l\quad\Longleftrightarrow\quad
\forall i,j\in I,\quad \mathrm{fl}(j)< l\ \Longrightarrow\ g_{ij}=\delta_{ij},
```

where $`g_{ij}`$ is the entry of the underlying matrix of $`g`$ and $`\delta_{ij}`$ is the corresponding entry of the identity matrix over $`A`$.

## Proof

This restates the definition: $`H_l`$ consists of the elements of $`U(J_T)`$ whose underlying matrices agree with the identity at every entry $`(i,j)`$ with $`\mathrm{fl}(j)< l`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L86-L86)

```lean
lemma mem_floorGroup : g ∈ GT l ↔ ∀ i j, floorOf j < l → g.1 i j = (1 : Matrix ..) i j := .rfl
```
