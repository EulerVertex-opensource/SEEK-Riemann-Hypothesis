---
type: definition
title: "Ascending convolution of a sequence of measures"
status: draft
depends_on: [grh_shape_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ascConv"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "378-378"
  statement_hash: "45649168d667"
  proof_hash: "45649168d667"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`A`$ be a commutative ring with involution equipped with a measure space structure. Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{\ast\}`$. On the full index set $`\{0,\dots,\varrho-1\}\sqcup(\kappa\sqcup\{\ast\})\sqcup\{0,\dots,\varrho-1\}`$, let $`J_T`$ be the [split Gram matrix](grh_split_gram.md) with middle block $`T`$, identity blocks pairing the two outer index sets, and zero blocks elsewhere. Write $`U(J_T)`$ for the group of invertible matrices $`g`$ on this index set satisfying $`g^{\mathrm H}J_Tg=J_T`$, where $`g^{\mathrm H}`$ is the conjugate transpose. Write $`G=U(J_T)`$ and equip it with the $`\sigma`$-algebra induced by the entrywise product $`\sigma`$-algebra on matrices over $`A`$.

For any sequence $`(\sigma_j)_{j\in\mathbb N}`$ of measures on $`U(J_T)`$, we write $`\sigma_0\ast_m\cdots\ast_m\sigma_{j-1}`$ for the measure on $`U(J_T)`$ defined by recursion on $`j\in\mathbb N`$:

```math
\sigma_0\ast_m\cdots\ast_m\sigma_{j-1}=\delta_{1_{U(J_T)}}\ \text{ if } j=0,\qquad
\sigma_0\ast_m\cdots\ast_m\sigma_{j}=\bigl(\sigma_0\ast_m\cdots\ast_m\sigma_{j-1}\bigr)\ast_m\sigma_j
\quad(j\in\mathbb N).
```

Here $`\delta_{1_{U(J_T)}}`$ is the Dirac measure at the group identity and $`\ast_m`$ is the multiplicative convolution specified below. The recursion starts with the Dirac measure and appends each successive factor on the right.

For measures $`\mu,\nu`$ on $`G`$, use the product $`\lambda=\mu\otimes\nu`$ on the product $`\sigma`$-algebra of $`G\times G`$. If $`\nu`$ is s-finite (a countable sum of finite measures), this product is given on each measurable $`E\subseteq G\times G`$ by the nonnegative integral
```math
\lambda(E)=\int_G \nu\bigl(\{h\in G:(g,h)\in E\}\bigr)\,d\mu(g).
```
If $`\nu`$ is not s-finite, set $`\lambda=0`$.

The convolution $`\mu\ast_m\nu`$ is the pushforward of $`\lambda`$ by any measurable map that agrees with $`(g,h)\mapsto gh`$ $`\lambda`$-almost everywhere, when such a map exists. Otherwise the convolution is zero if $`\lambda=0`$ and is $`\delta_{c_G}`$ if $`\lambda\ne0`$, where $`c_G`$ is the point selected from the nonempty codomain $`G`$ by applying item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) to the everywhere-false predicate on $`G`$, which has no witness. The same $`c_G`$ is used for every convolution on $`G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L378-L378)

```lean
/-- For measures σ_l on a group, the convolution σ_0 ∗ ⋯ ∗ σ_{j−1} in ascending order; the Dirac
measure at 1 if j = 0. -/
def ascConv | 0 => dirac 1 | j + 1 => ascConv j ∗ₘ σ j
```
