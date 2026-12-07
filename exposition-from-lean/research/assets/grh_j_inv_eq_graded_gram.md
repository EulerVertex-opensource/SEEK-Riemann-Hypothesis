---
type: lemma
title: "Inverse of the Gram matrix of a grading"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_graded_gram, grh_grading_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.J_inv_eq_gradedGram"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "88-89"
  statement_hash: "729822b7daf3"
  proof_hash: "600dc7accd79"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, let $`X`$ be an index set, and fix $`s\in\mathbb N`$, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V`$ be a [space](../definitions/grh_space_2.md) over $`E`$ indexed by $`\iota`$ with signature $`\varepsilon`$. Thus $`V`$ has a matrix $`J_V`$ over $`E`$ and an invertible adelic matrix $`x_V`$ satisfying $`x_V^*(J_V)_{\mathbb A}x_V=J_{\varepsilon,\mathbb A}`$, where $`(J_V)_{\mathbb A}`$ is the entrywise adelic image and the [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the identity at the finite places.

The string index set is $`\{0,\ldots,s-1\}`$, empty for $`s=0`$. For a bijection $`e\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$ and $`t\in E`$, let $`J_{e,t}`$ be the [graded Gram matrix](../definitions/grh_graded_gram.md), obtained by transporting the following blocks along $`e`$ in both indices. The $`X`$ block is the identity, the mixed blocks are zero, and for $`a,b\in\{0,\ldots,s-1\}`$, the string block has $`(a,b)`$ entry $`-t`$ when $`a=b=s-1-b`$, entry $`1`$ when $`a=s-1-b`$ and $`a\ne b`$, and entry $`0`$ otherwise. The reversal $`b\mapsto s-1-b`$ uses ordinary subtraction on $`\{0,\ldots,s-1\}`$.

Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. Its data are a bijection $`e=e_Y\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$, the equality $`J_V=J_{e,N}`$, the conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ with $`c\ne0`$ and $`\overline c=c`$. Assume $`X`$ is finite. Then

```math
J_V^{-1}=J_{e,N^{-1}}.
```

Here the matrix inverse is the total inverse, which takes the value zero on singular matrices.

## Proof

In the coordinates of $`e`$, both $`J_{e,N^{-1}}`$ and $`J_{e,N}`$ are the identity on $`X`$ and, on the string, are supported on the antidiagonal $`b=s-1-a`$ with entries $`1`$ off the diagonal and $`-N^{-1}`$, respectively $`-N`$, on it. Since reversal is an involution and $`(-N^{-1})(-N)=1`$, their product is the identity, and a left inverse of a square matrix is its inverse.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L88-L89)

```lean
@[simp] lemma Grading.J_inv_eq_gradedGram : V.J⁻¹ = gradedGram Y.indexEquiv N⁻¹ := inv_eq_left_inv
  (by simp [Y.2, gradedGram, entrywise, reindex_equiv Y.indexEquiv]; grind [Grading])
```
