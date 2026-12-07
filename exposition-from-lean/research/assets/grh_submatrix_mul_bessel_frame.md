---
type: lemma
title: "Restriction of a matrix product to the Bessel frame"
status: draft
source:
  kind: note
depends_on: [grh_apply_inr_of_mem_bessel_u]
uses_definitions: [grh_bessel_frame, grh_frame_matrix, grh_shape_2, grh_middle_index, grh_bessel_index, grh_split_gram, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "submatrix_mul_besselFrame"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "180-182"
  statement_hash: "7dcab90267e2"
  proof_hash: "3a310a33a92e"
---

## Statement

Let $`A`$ be a commutative ring with involution and let $`\mathfrak s=(r,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), with $`r\in\mathbb N`$, $`\kappa`$ a finite set, and $`k_0\in\kappa`$. Write $`\mathrm{Fin}(d)=\{0,\ldots,d-1\}`$, let $`I_{\mathrm{mid}}=\kappa\sqcup\{\ast\}`$ be the [middle index set](../definitions/grh_middle_index.md), and let $`I_{\mathrm{Bessel}}=\mathrm{Fin}(r)\sqcup(I_{\mathrm{mid}}\sqcup\mathrm{Fin}(r))`$ be the [Bessel index set](../definitions/grh_bessel_index.md). Denote the index of $`\ast`$ in the middle block of $`I_{\mathrm{Bessel}}`$ by $`z`$. Let $`T`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$, and let $`J_T`$ be its [split Gram matrix](../definitions/grh_split_gram.md), with middle block $`T`$, identity blocks pairing the first and last blocks in both directions, and all other blocks zero. Let $`x'\in U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*J_Tg=J_T\}`$, where $`g^*`$ is the conjugate transpose, and let $`m,n`$ be arbitrary index sets. Suppose $`x'`$ belongs to the [Bessel subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$, the subgroup of $`U(J_T)`$ consisting of block upper triangular matrices with identity diagonal blocks for the levels $`a`$ on the first block, $`r`$ on the middle block, and $`2r-a`$ on the last block, with $`a\in\mathrm{Fin}(r)`$ in the first and last blocks.

Write $`X`$ for the underlying matrix of $`x'`$ and $`f\colon\mathrm{Fin}(r+1)\to I_{\mathrm{Bessel}}`$ for the [Bessel frame](../definitions/grh_bessel_frame.md), which sends $`a< r`$ to index $`a`$ in the first block and sends $`r`$ to $`z`$. For row and column maps $`u,v`$, write $`N[u,v]`$ for the matrix with entries $`N_{u(i),v(j)}`$; in particular $`x'[f,f]=X[f,f]`$ is the [frame submatrix](../definitions/grh_frame_matrix.md) of $`x'`$. Then for every $`m\times I_{\mathrm{Bessel}}`$ matrix $`M`$ over $`A`$ and every map $`\phi\colon n\to m`$,

```math
(MX)[\phi,f]=M[\phi,f]\,x'[f,f].
```

## Proof

Since $`x'\in\mathsf U`$ is block upper triangular with identity diagonal blocks, each column of $`X`$ indexed by $`f(j)`$ (an index in the first block, or $`z`$) vanishes in all rows of the middle and last blocks except row $`z`$. Hence the sum $`(MX)_{\phi(i),f(j)}=\sum_k M_{\phi(i),k}X_{k,f(j)}`$ runs only over rows $`k=f(p)`$ with $`p\in\mathrm{Fin}(r+1)`$, which is the $`(i,j)`$ entry of $`M[\phi,f]\,x'[f,f]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L180-L182)

```lean
lemma submatrix_mul_besselFrame (M : Matrix m _ A) (e : n → m) :
  (M * x'.1.1).submatrix e 𝔰.besselFrame = M.submatrix e 𝔰.besselFrame * frameMatrix x' :=
  ext (by simp [sum_univ_castSucc, apply_inr_of_mem_besselU hx'])
```
