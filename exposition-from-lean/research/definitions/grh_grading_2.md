---
type: definition
title: "A grading of a space by an identity block and a string"
status: draft
depends_on: [grh_graded_gram, grh_cm_type_2, grh_place_embedding, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Grading"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "32-36"
  statement_hash: "6934de12efca"
  proof_hash: "2bc1789b21b4"
uses_definitions: []
---

## Statement

A grading presents the matrix of a fixed space as an identity block together with a string block, and includes a nonzero scalar fixed by the star operation.

Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md): $`E`$ is a number field, $`E`$ is a CM field, and $`E`$ carries a [choice of complex embedding for each infinite place](grh_place_embedding.md). Let $`\iota`$ be a finite set, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and fix a [space](grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$. Write $`J=J_V\in E^{\iota\times\iota}`$ for its Gram matrix, and write $`z^\star`$ for the specified star operation on $`E`$. For each $`N\in E`$, set $`X`$, and $`s\in\mathbb N`$, a grading $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ consists of the following data, subject to the following required properties:

- A bijection $`e_Y\colon X\sqcup\{0,\dots,s-1\}\xrightarrow{\sim}\iota`$, the grading bijection.
- It is required that

  $`\displaystyle J_{e_Y(u),e_Y(v)}=\begin{pmatrix}I_X&0\\0&B_N\end{pmatrix}_{u,v} \qquad(u,v\in X\sqcup\{0,\dots,s-1\}),`$

  where $`(I_X)_{x,y}`$ is $`1`$ if $`x=y`$ and $`0`$ otherwise, and, for $`a,b\in\{0,\dots,s-1\}`$,

  $`\displaystyle (B_N)_{a,b}=\begin{cases} -N,&a=b^{\mathrm{rev}}\text{ and }a=b,\\ 1,&a=b^{\mathrm{rev}}\text{ and }a\ne b,\\ 0,&a\ne b^{\mathrm{rev}}. \end{cases}`$

  Here $`b^{\mathrm{rev}}=s-1-b`$ is reversal within $`\{0,\dots,s-1\}`$; when $`s=0`$, this block has no entries. Thus reversal applies only to the string indices. Equivalently, $`J`$ is the [graded Gram matrix](grh_graded_gram.md) $`J_{e_Y,N}`$.
- It is required that $`N\ne0`$ and $`N^\star=N`$.
- A chosen scalar $`c\in E`$, for which it is required that $`c\ne0`$ and $`c^\star=c`$.

There is no additional relation between $`c`$ and $`N`$. No separate finiteness hypothesis on $`X`$ is imposed: the bijection $`e_Y`$ forces $`X`$ to be finite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L32-L36)

```lean
structure Grading N X s where
  indexEquiv : X ⊕ Fin s ≃ ι
  gram_eq : V.J = gradedGram indexEquiv N
  N_spec : N ≠ 0 ∧ star N = N
  c : {c : E // c ≠ 0 ∧ star c = c}
```
