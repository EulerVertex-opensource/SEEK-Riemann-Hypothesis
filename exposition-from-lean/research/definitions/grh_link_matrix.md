---
type: definition
title: "Matrix of the middle coordinates before and after applying the inverse"
status: draft
depends_on: [grh_shape_2, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "linkMatrix"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "59-59"
  statement_hash: "fac638d9fe97"
  proof_hash: "0731785191b9"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring with involution and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is its distinguished index. Put $`F=\{0,\ldots,\varrho-1\}`$, with $`F=\varnothing`$ when $`\varrho=0`$. The middle index set is $`M=\kappa\sqcup\{\ast\}`$, where $`\ast`$ indexes the extra coordinate for $`z`$. The full index set is $`B=F\sqcup(M\sqcup F)`$. Write $`\iota:M\hookrightarrow B`$ for the middle inclusion.

Let $`T\in R^{M\times M}`$ be arbitrary. Its [split Gram matrix](grh_split_gram.md) $`J=J_T`$ has middle block $`T`$ and pairs the two outer copies of $`F`$ by identity blocks. Take $`\gamma\in U(J)=\{g\in\mathrm{GL}_B(R):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose.

We write $`L_\gamma`$ for the matrix with rows indexed by $`M\sqcup M`$ and columns indexed by $`B`$ defined as follows. Write $`(i,1)`$ and $`(i,2)`$ for the copies of $`i\in M`$ in the first and second summand of $`M\sqcup M`$. For $`i\in M`$ and $`j\in B`$, its entries are

```math
(L_\gamma)_{r,j}=
\begin{cases}
1_R & r=(i,1),\ j=\iota(i),\\
0_R & r=(i,1),\ j\ne\iota(i),\\
(\gamma^{-1})_{\iota(i),j} & r=(i,2).
\end{cases}
```

Thus the first row block consists of the middle rows of the identity matrix and the second consists of the middle rows of the underlying matrix of $`\gamma^{-1}`$. Acting on a column $`t\in R^B`$, the matrix returns the middle coordinates of $`t`$ in the first copy of $`R^M`$ and the middle coordinates of $`\gamma^{-1}t`$ in the second.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L59-L59)

```lean
/-- For γ in the unitary group of the whole space, the matrix of the map sending t to the pair
of middle blocks (coordinates on V_ϱ) of t and of γ⁻¹t. -/
def linkMatrix := let m (x : T.G) := x.1.1.toRows₂.toRows₁; (m 1).fromRows (m γ⁻¹)
```
