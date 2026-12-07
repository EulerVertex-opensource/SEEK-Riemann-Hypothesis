---
type: lemma
title: "Extension by zero intertwines the floor block with the full matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_of, grh_split_gram, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inclMatrix_mulVec_floor_block"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "181-184"
  statement_hash: "dc1ba6dbcc61"
  proof_hash: "eec0e1cacc6f"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`I`$ for the full basis index set, formed by adjoining a left and a right copy of $`\{0,\ldots,\varrho-1\}`$ to the middle index set $`\kappa\sqcup\{z\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity pairings between the two outer copies. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ on $`I`$ is $`a`$ on the two outer indices labelled by $`a\in\{0,\ldots,\varrho-1\}`$, $`\varrho+1`$ on $`\kappa`$, and $`\varrho`$ on $`z`$.

Let $`l\in\mathbb N`$ and let $`s`$ belong to $`U(J_T)=\{S\in\mathrm{GL}_I(A):S^*J_TS=J_T\}`$, where $`S^*`$ denotes conjugate transpose. Write $`S`$ for the matrix underlying $`s`$. Assume $`l\le\varrho`$ and $`s\in H_l`$, meaning that $`S_{ij}=\delta_{ij}`$ for all $`i,j\in I`$ with $`\mathrm{fl}(j)< l`$. Put $`I_l=\{i\in I:l\le\mathrm{fl}(i)\}`$. Let $`E`$ be the inclusion matrix $`P_\iota`$ of the inclusion $`\iota\colon I_l\hookrightarrow I`$, acting on vectors by extension by zero, and let $`S_l=S[I_l,I_l]`$ be the square submatrix on $`I_l`$. Then for every $`u:I_l\to A`$,

```math
E(S_lu)=S(Eu).
```

## Proof

Since $`l\le\varrho`$, every $`i\notin I_l`$ is a hyperbolic index whose opposite index $`i^\vee`$ also has floor below $`l`$. Column $`i^\vee`$ of $`S`$ is an identity column and row $`i^\vee`$ of $`J_T`$ is the coordinate row at $`i`$, so the $`(i^\vee,j)`$ entry of $`S^*J_TS=J_T`$ gives $`S_{ij}=\delta_{ij}`$; in particular $`S_{ij}=0`$ for $`j\in I_l`$. Hence $`(S(Eu))_i=\sum_{j\in I_l}S_{ij}u_j`$ equals $`(S_lu)_i`$ for $`i\in I_l`$ and $`0`$ otherwise, which is $`E(S_lu)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L181-L184)

```lean
lemma inclMatrix_mulVec_floor_block (hl : l ≤ 𝔰.ϱ) (h : s ∈ GT l) u : inclMatrix A (↑) *ᵥ
  s.1.1.toSquareBlockProp (l ≤ floorOf ·) *ᵥ u = s.1.1 *ᵥ inclMatrix A (↑) *ᵥ u := by
  simp [mul_inclMatrix, -funext_iff]; rcongr; apply
    (inclMatrix_val_mulVec ..).trans; simp [toSquareBlockProp]; grind
```
