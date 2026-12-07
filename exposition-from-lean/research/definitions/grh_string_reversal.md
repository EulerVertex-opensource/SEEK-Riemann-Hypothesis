---
type: definition
title: "Reversal of the string indices of a grading"
status: draft
depends_on: [grh_space_2, grh_grading_2, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.stringReversal"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "19-19"
  statement_hash: "e4a97a7fc60f"
  proof_hash: "7dcf5dd6a8b8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a choice of complex embedding inducing each infinite place of $`E`$. Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [space](grh_space_2.md) with sign function $`\varepsilon`$. Its data are a matrix $`J=J_V`$ over $`E`$ indexed by $`\iota\times\iota`$ and an invertible matrix $`x`$ over the adeles of $`E`$ with the same indices. It is required that $`x^*J_{\mathbb A}x`$ equals $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at every finite place. Here $`x^*`$ is the conjugate transpose and $`J_{\mathbb A}`$ is obtained by applying the diagonal adelic embedding to each entry of $`J`$.

Let $`s\in\mathbb N`$, $`N\in E`$, and $`X`$ be a set. Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with these parameters. It consists of a bijection $`e=e_Y\colon X\sqcup\{0,\dots,s-1\}\to\iota`$, the required equality $`J=J_{e,N}`$, the required conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ with $`c\ne0`$ and $`\overline c=c`$. The [graded Gram matrix](grh_graded_gram.md) $`J_{e,N}`$ uses the identity block on $`X`$ and a string block whose $`(a,b)`$ entry is zero unless $`a+b=s-1`$. When $`a+b=s-1`$, the entry is $`-N`$ if $`a=b`$ and $`1`$ otherwise.

Identify $`X`$ and $`\{0,\dots,s-1\}`$ with the two summands of the disjoint union. We write $`\mathrm{rev}_Y\colon\iota\to\iota`$ for the reversal of the string indices of $`Y`$, the function given by

```math
\mathrm{rev}_Y(i)=\begin{cases}
 e(u), & e^{-1}(i)=u\in X,\\
 e(s-1-j), & e^{-1}(i)=j\in\{0,\dots,s-1\}.
\end{cases}
```

In the second case $`j< s`$, so $`s-1-j`$ is an ordinary nonnegative difference and lies in $`\{0,\dots,s-1\}`$. When $`s=0`$ the string summand is empty and $`\mathrm{rev}_Y`$ is the identity on $`\iota`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L19-L19)

```lean
/-- The involution of the basis indices of V that fixes the indices of X and exchanges the
string vectors i and s − 1 − i. -/
def Grading.stringReversal i := Y.indexEquiv ((Y.indexEquiv.symm i).map id .rev)
```
