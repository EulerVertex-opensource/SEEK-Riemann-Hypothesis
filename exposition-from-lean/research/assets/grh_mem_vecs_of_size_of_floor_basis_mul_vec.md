---
type: lemma
title: "A size bound for floor-basis coordinates"
status: draft
source:
  kind: note
depends_on: [grh_gram_floor_basis]
uses_definitions: [grh_has_mat_size, grh_floor_basis, grh_place_2, grh_middle_index, grh_split_gram, grh_bessel_index, grh_size_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.mem_vecsOfSize_of_floorBasis_mulVec"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "95-99"
  statement_hash: "fa84824828b1"
  proof_hash: "b576ccc913ce"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`\mathfrak s`$ a shape, and $`m,j\in\mathbb N`$. Let $`T`$ be a matrix over $`A`$ indexed by the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{*\}`$, where $`\kappa`$ is the finite index set of the shape. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, and let $`b\in\{0,\ldots,\varrho\}`$, where $`\varrho`$ is the number of hyperbolic planes of $`\mathfrak s`$. Write $`B_k`$ for the size sets of $`\Gamma`$, and say that a vector has size $`k`$ if all its coordinates lie in $`B_k`$.

Put $`P_b=\{0,\ldots,m-1\}\sqcup\{a\in\{0,\ldots,\varrho-1\}:b\le a\}`$ and $`I_b=\{0,1\}\sqcup P_b\sqcup\iota\sqcup P_b`$, with disjoint unions associated to the right. Let $`D=B_{F,b}`$ be the [floor-basis matrix](../definitions/grh_floor_basis.md), with columns indexed by $`I_b`$ and rows indexed by the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$. For every $`x:I_b\to A`$, if $`Dx`$ has size $`j`$, then $`x`$ has size $`j+4`$.

## Proof

Let $`B_F`$ be the matrix of the hyperbolic basis of $`F`$. By the data condition of the gauge, every entry of $`B_F`$ lies in $`B_1`$. In the definition of $`D`$, the block matrix is $`\mathrm{diag}(B_F,I)`$, with the identity indexed by two copies of $`\{a\in\{0,\ldots,\varrho-1\}:b\le a\}`$. The inclusion matrix on the right selects a single column of this block matrix for each chart coordinate. The two initial columns, the two copies of the $`\{0,\ldots,m-1\}`$ columns, and the $`\iota`$ columns select their corresponding columns in $`B_F`$. The two copies of the remaining outer indices select columns in the identity block. The inclusion matrix on the left embeds the rows of $`B_F`$ into the middle summand of the ambient row index and the two copies of the selected outer indices into the corresponding outer summands. This row map is injective because the summands are disjoint and the subset inclusions are injective. Thus each entry of $`D`$ is an entry of $`B_F`$, an entry of the identity, or a zero in a row outside the image. Since $`0,1\in B_1`$, every entry of $`D`$ lies in $`B_1`$. The involution preserves $`B_1`$ by the definition of a size, so the conjugate transpose $`D^*`$ has matrix size $`1`$.

By the [size axioms](../definitions/grh_size_2.md), every entry of $`J_T`$ lies in $`B_1`$. Put $`r=|I_{\mathrm{Bessel}}|`$. Each entry of $`D^*J_T`$ is a sum over $`I_{\mathrm{Bessel}}`$ of products of two elements of $`B_1`$, so every summand lies in $`B_2`$. There are $`r\le r+1`$ summands, hence the sum axiom puts the entry in $`B_3`$. Now set $`y=Dx`$. Each coordinate of $`(D^*J_T)y`$ is a sum over the same $`r`$ indices. Since every coordinate of $`y`$ lies in $`B_j`$, each product lies in $`B_{3+j}`$, and the sum axiom puts the coordinate in $`B_{j+4}`$. By associativity of finite matrix and vector multiplication,

```math
(D^*J_T)y=(D^*J_TD)x.
```

By [the Gram matrix of the floor basis](grh_gram_floor_basis.md), the matrix $`D^*J_TD`$ is the block sum of the two-by-two matrix with zero diagonal and off-diagonal entries $`1`$, and the hyperbolic Gram matrix on $`P_b\sqcup\iota\sqcup P_b`$ with middle block the identity. In each row the single designated coefficient $`1`$ selects the other coordinate of the initial pair, the corresponding coordinate in the opposite copy of $`P_b`$, or the same coordinate of $`\iota`$, respectively. All other coefficients are zero. Consequently $`(D^*J_TD)x`$ is obtained from $`x`$ by swapping the first two coordinates and exchanging the two copies of $`P_b`$ while fixing $`\iota`$. This coordinate permutation is an involution, so every coordinate of $`x`$ occurs in $`(D^*J_TD)x`$ and therefore lies in $`B_{j+4}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L95-L99)

```lean
lemma mem_vecsOfSize_of_floorBasis_mulVec {x} (h : F.floorBasis b *ᵥ x ∈ Γ.vecsOfSize j) :
  x ∈ Γ.vecsOfSize (j + 4) := by
  have := ((by simp [HasMatSize, floorBasis, mul_apply, -ite_mul, sum_boole_mul, -star_sum,
    Γ.data_mem_ofSize.2.1 _] : Γ.HasMatSize 1 (F.floorBasis b)ᴴ).mul Γ.gram_mem_ofSize.1).mulVec h
  simp_all +arith [gram_floorBasis, dotProduct]
```
