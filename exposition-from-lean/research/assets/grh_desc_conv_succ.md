---
type: lemma
title: "Successor identity for descending convolution"
status: draft
source:
  kind: note
depends_on: [grh_desc_conv_add]
uses_definitions: [grh_desc_conv, grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "descConv_succ"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "415-416"
  statement_hash: "240b5f6718fe"
  proof_hash: "399b96d36402"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index type, and $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{\ast\}`$ and $`B=\{0,\dots,\rho-1\}\sqcup M\sqcup\{0,\dots,\rho-1\}`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$. Write $`J_T`$ for the $`B\times B`$ split Gram matrix with middle block $`T`$, identity blocks pairing the two outer copies of $`\{0,\dots,\rho-1\}`$, and all other blocks zero. Equip $`G=U(J_T)=\{g\in\mathrm{GL}_B(A):g^*J_Tg=J_T\}`$ with its Borel measurable structure, where $`g^*`$ is the conjugate transpose.

Let $`\sigma`$ be a sequence of measures on $`G`$ such that $`\sigma(l)`$ is s-finite for every $`l\in\mathbb N`$. Write $`D(a,n)=\sigma(a+n-1)*\cdots*\sigma(a)`$ for the [descending convolution](../definitions/grh_desc_conv.md), the recursively defined measures with $`D(a,0)=\delta_{1_G}`$ and $`D(a,n+1)=D(a+1,n)*\sigma(a)`$, where $`*`$ is multiplicative convolution. Then for every $`i\in\mathbb N`$,

```math
D(0,i+1)=\sigma(i)*D(0,i).
```

## Proof

[Splitting a descending convolution into consecutive blocks](./grh_desc_conv_add.md) with starting index $`0`$ and lengths $`i`$ and $`1`$ gives $`D(0,i+1)=D(i,1)*D(0,i)`$. By the recursion, $`D(i,1)=\delta_{1_G}*\sigma(i)=\sigma(i)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L415-L416)

```lean
lemma descConv_succ i : descConv σ 0 (i + 1) =
  σ i ∗ₘ descConv σ 0 i := by simp [↓descConv_add, descConv]
```
