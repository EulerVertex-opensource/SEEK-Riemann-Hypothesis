---
type: lemma
title: "Entrywise change of rings for the split lattice Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lat_middle, grh_split_gram, grh_lat_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.map_splitGram_latMiddle"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "29-30"
  statement_hash: "03c5ed624c50"
  proof_hash: "085ae25b36ce"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum over $`E`$ of shape $`\mathfrak s`$. For commutative rings $`R,R'`$ and a unital ring homomorphism $`f:R\to R'`$, let $`f_*`$ denote entrywise application of $`f`$. Then, as matrices with rows and columns indexed by $`\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\dots,\varrho-1\}`$,

```math
f_*\bigl(J_{T^{\mathrm{lat}}_{S,R}}\bigr)
=J_{T^{\mathrm{lat}}_{S,R'}},
```

where $`T^{\mathrm{lat}}_{S,R}`$ is the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md) over $`R`$ and $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$.

## Proof

Let $`N\in\mathbb N`$ be the natural number of $`S`$ and let $`N_A`$ be its image in a commutative ring $`A`$. By the definitions of $`T^{\mathrm{lat}}_{S,A}`$ and of the [lattice-basis middle Gram matrix](../definitions/grh_lat_middle_gram.md), the middle matrix $`T_A=T^{\mathrm{lat}}_{S,A}`$, in the block order $`\kappa,\{*\}`$, is

```math
T_A=\begin{pmatrix}D_A&c_A\\ c_A^{\mathsf T}&-N_A\end{pmatrix}.
```

Here $`D_A=\mathrm{diag}_{k_0}(0_A)`$ is diagonal by the definition of the diagonal scaling at one index. Its $`k_0`$ diagonal entry is $`0_A`$, and all its other diagonal entries are $`1_A`$. The column $`c_A`$ has entry $`-1_A`$ at $`k_0`$ and entry $`0_A`$ everywhere else. The bottom-right block is a singleton. By the definitions of the split Gram matrix and of the hyperbolic Gram matrix, the full matrix in the order first copy of $`\{0,\dots,\varrho-1\}`$, middle index set, second copy of $`\{0,\dots,\varrho-1\}`$ is

```math
J_{T_A}=\begin{pmatrix}0&0&I_A\\ 0&T_A&0\\ I_A&0&0\end{pmatrix},
```

where each $`I_A`$ pairs equal indices in the two copies of $`\{0,\dots,\varrho-1\}`$ with $`1_A`$ and unequal indices with $`0_A`$. The homomorphism $`f`$ preserves zero, one, and additive inverses. It also sends $`N_R`$ to $`N_{R'}`$. The index tests in $`D_A`$, $`c_A`$, and $`I_A`$ are the same over both rings, and transposition only exchanges the row and column indices of $`c_A`$. Thus applying $`f`$ to the entries of the middle block gives $`T_{R'}`$, applying it to the two identity blocks gives $`I_{R'}`$, and applying it to every zero block gives the corresponding zero block. Equality at every pair of indices gives the asserted matrix equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L29-L30)

```lean
lemma map_splitGram_latMiddle : (S.latMiddle R).splitGram.map f =
  (S.latMiddle _).splitGram := by aesop
```
