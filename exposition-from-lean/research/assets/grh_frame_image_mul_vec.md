---
type: lemma
title: "Matrix–vector multiplication using the frame columns"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameImage_mulVec"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "155-156"
  statement_hash: "cba4fcfe3be0"
  proof_hash: "f397b63ccade"
---

## Statement

Let $`A`$ be a commutative ring and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`B=\{0,\ldots,\varrho-1\}\sqcup\bigl((\kappa\sqcup\{\ast\})\sqcup\{0,\ldots,\varrho-1\}\bigr)`$ and $`F=\{0,\ldots,\varrho\}`$. The frame map $`f:F\to B`$ sends each $`j<\varrho`$ to its copy in the first summand and sends $`\varrho`$ to the singleton index in the middle summand. For a $`B\times B`$ matrix $`M`$ over $`A`$, define its [frame image](../definitions/grh_frame_image.md) $`M[\ast,f]`$ by $`M[\ast,f]_{ij}=M_{i,f(j)}`$ for $`i\in B`$ and $`j\in F`$. Then for every $`B\times B`$ matrix $`\gamma`$ over $`A`$ and every $`x:F\to A`$,
```math
\gamma[\ast,f]x=\gamma\bigl(I_B[\ast,f]x\bigr),
```
where $`I_B`$ is the identity matrix indexed by $`B`$ and the products with $`x`$ and with $`I_B[\ast,f]x`$ are matrix–vector products.

## Proof

Set $`P=I_B[\ast,f]`$. For $`k\in B`$ and $`j\in F`$, the entry $`P_{kj}`$ is $`1`$ when $`k=f(j)`$ and $`0`$ otherwise. Thus for each $`i\in B`$ and $`j\in F`$,
```math
(\gamma P)_{ij}=\sum_{k\in B}\gamma_{ik}P_{kj}=\gamma_{i,f(j)}=\gamma[\ast,f]_{ij}.
```
This is column selection by right matrix multiplication applied to $`f`$. Since $`B`$ and $`F`$ are finite, distributivity and associativity in $`A`$ give, for each $`i\in B`$,
```math
\begin{aligned}
\bigl(\gamma[\ast,f]x\bigr)_i
&=\sum_{j\in F}\left(\sum_{k\in B}\gamma_{ik}P_{kj}\right)x_j\\
&=\sum_{k\in B}\gamma_{ik}\left(\sum_{j\in F}P_{kj}x_j\right)\\
&=\bigl(\gamma(Px)\bigr)_i.
\end{aligned}
```
The middle equality expands the products, interchanges the two finite sums, and regroups the factors. Equality at every $`i\in B`$ proves the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L155-L156)

```lean
lemma frameImage_mulVec γ x : @frameImage A 𝔰 γ *ᵥ x =
  γ *ᵥ frameImage 1 *ᵥ x := by simp [← mul_inclMatrix]
```
