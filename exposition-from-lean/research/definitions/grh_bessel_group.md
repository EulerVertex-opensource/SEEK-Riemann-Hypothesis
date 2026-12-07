---
type: definition
title: "Bessel subgroup attached to a grading"
status: draft
depends_on: [grh_agree_with_one_on, grh_grade_of, grh_rat_coord_matrix, grh_space_2, grh_grading_2, grh_graded_gram, grh_graded_blocks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.besselGroup"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "68-69"
  statement_hash: "a5cfc5138311"
  proof_hash: "6d09784b3ff4"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, at each infinite place, with a chosen complex embedding inducing that place. Let $`\iota`$ be a finite set, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a vector of signs, let $`X`$ be a set, let $`s\in\mathbb N`$, and let $`N\in E`$. Fix a [space](grh_space_2.md) $`V=(J,x)`$, where $`J`$ is an $`\iota\times\iota`$ matrix over $`E`$ and $`x\in\mathrm{GL}_{\iota}(\mathbb A_E)`$. Here $`\mathbb A_E`$ is the product of one copy of $`\mathbb C`$ for each infinite place and the ring of finite adeles. Writing $`J_{\mathbb A_E}`$ for the image of $`J`$ under the diagonal embedding defined using the chosen complex embeddings, the space satisfies that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at the finite adeles. The symbol $`*`$ denotes conjugate transpose on matrices and CM conjugation on elements of $`E`$.

A [grading](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ consists of a bijection $`e=e_Y\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$, the required equality $`J=J_{e,N}`$, the required conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ for which $`c\ne0`$ and $`\overline c=c`$ are required. The [graded Gram matrix](grh_graded_gram.md) $`J_{e,N}`$ is the [reindexed block-diagonal matrix](grh_graded_blocks.md) $`I_X\oplus_{e,e}B`$ with row and column indexing $`e`$, the identity block $`I_X`$ on $`X`$, and the string block $`B`$ with $`(a,b)`$ entry $`-N`$ if $`a=b`$ and $`a+b=s-1`$, $`1`$ if $`a\ne b`$ and $`a+b=s-1`$, and $`0`$ otherwise. An index is a string index if its preimage under $`e`$ lies in the string summand. Write $`\mathrm{gr}_Y`$ for the [integer grade](grh_grade_of.md): $`\mathrm{gr}_Y(i)=0`$ on indices from $`X`$ and $`\mathrm{gr}_Y(i)=s-1-2a`$ on the index of the $`a`$-th string vector, with the arithmetic taken in $`\mathbb Z`$. Define $`t(k)=0`$ for a string index and $`t(k)=1`$ for an index from $`X`$.

Let $`G=G(E,\varepsilon)`$ be the product of the complex unitary groups for $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the finite adelic unitary group for the identity form. For $`g\in G`$, write $`g_{\mathbb A_E}`$ for its matrix assembled from these components and let $`M_V(g)=xg_{\mathbb A_E}x^{-1}`$ be its [adelic matrix in rational coordinates](grh_rat_coord_matrix.md). We write $`B_Y\subseteq G`$ for the Bessel subgroup of $`Y`$: the subgroup of $`G`$ with the inherited group operations and with membership given by

```math
g\in B_Y
\quad\Longleftrightarrow\quad
\forall i,k\in\iota,\quad
\bigl(t(k)\le \mathrm{gr}_Y(k)\ \land\ \mathrm{gr}_Y(i)\le \mathrm{gr}_Y(k)\bigr)
\ \Longrightarrow\ M_V(g)_{ik}=\delta_{ik}.
```

Here $`i`$ is the row index, $`k`$ is the column index, and $`\delta_{ik}`$ is the identity matrix entry in $`\mathbb A_E`$. Thus each string basis vector of nonnegative grade is fixed modulo the span of basis vectors of strictly higher grade. When $`s=0`$ the condition is vacuous and the subgroup is all of $`G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L68-L69)

```lean
/-- The subgroup of the g in G whose matrix in rational coordinates fixes each string vector of
grade ≥ 0 up to string vectors of higher grade. -/
def besselGroup := (agreeWithOneOn (fun i k ↦ ite (Y.indexEquiv.symm k).isRight 0 1 ≤ Y.gradeOf k ∧
  Y.gradeOf i ≤ Y.gradeOf k) _).comap V.ratCoordMatrix.toHomUnits
```
